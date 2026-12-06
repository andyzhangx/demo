# Azure Disk CSI SCSI device deletion: regression assessment, kernel hangs, and mitigation boundaries

**Investigation snapshot: December 6, 2026.** This analysis combines public upstream code, release history, kernel changes, AKS documentation and reported stack signatures. It does not claim a reproduced customer root cause. Customer identifiers, personal correspondence, credentials and private diagnostic artifacts are intentionally excluded.

## Executive summary

The evidence supports a **credible CSI-triggered exposure or compatibility-regression hypothesis on affected kernels**:

- Azure Disk CSI [PR #3856](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3856) introduced proactive SCSI device deletion during `NodeUnstageVolume`, before the later controller detach completes.
- Older kernels have a documented SCSI queue-progress defect during device removal/recovery. It can strand requests and hang removal.
- A reported CSI task waiting in `sdev_store_delete → mutex_lock`, alongside `storvsc_remove_lun → del_gendisk → blk_mq_freeze_queue_wait`, is consistent with concurrent teardown and a shared host-lock/queue-progress problem.

**A kernel bug does not make the CSI behavior change irrelevant. Conversely, a new driver-triggered path does not prove the driver created the underlying kernel defect.** The complete incident wait graph, actual managed-driver build and effective flags are still needed for definitive attribution.

A fixed AKS node image addresses the underlying kernel defect. The scanning changes proposed in [PR #3955](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3955) address related discovery and LUN-reuse races; these are complementary concerns, not interchangeable fixes.

## 1. Correct PR identities and introduction timeline

Two similarly referenced PRs must not be confused:

| PR | Change | Status at investigation |
|---|---|---|
| [#3856](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3856) | Avoid stale device cache inconsistencies; adds the relevant NodeUnstage SCSI deletion path | Merged October 13, 2026 |
| [#3882](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3882) | Backport of #3856 to release-1.34 | Merged; included in **v1.34.8** |
| [#3864](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3864) | Separate readonly-remount and NVMe identity follow-up | **Open, not merged** |
| [#3955](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3955) | Scanning, rediscovery, LUN-reuse and NVMe discovery changes | **Open, not merged** |

A link to #3864 is not evidence that #3856's change was unmerged, nor that #3864's proposed code was already deployed. The upstream introduction is **v1.34.8**, not v1.34.9. An AKS deployment may first receive the behavior in a later rollout; that requires independent rollout evidence.

Symptoms predating the October 13 merge cannot all be attributed to #3856 without evidence of an earlier downstream patch or a different triggering change.

## 2. Exact deletion-flag history: enabled → disabled by default → enabled by default

| Upstream version | NodeUnstage SCSI deletion | `--enable-scsi-device-deletion` | Relevant filesystem-shutdown behavior |
|---|---|---|---|
| **v1.34.7** | No proactive deletion added by #3856 | Not present | Earlier cleanup path |
| **v1.34.8 / v1.34.9** | Enabled for the SCSI `sd*` path | Not present | New shutdown/unmount/flush/delete flow |
| **v1.34.10** | Disabled by default | Present, default **false** | Shutdown remains; the flag gates deletion |
| **v1.34.11** | Enabled by default | Present, default **true** | Both relevant shutdown and deletion are conditional on the flag and SCSI `sd*` device |

The flag was introduced by [#3959](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3959), backported through [#3961](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3961).

### Which PR changed the default back to true? Is master also true?

**[#3979](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3979)** changed the default from false to true on `master`, merged **November 11, 2026**. Its title is:

> fix: only shut down the filesystem when the SCSI device is deleted on unstage

Despite that title, its diff also changes the deletion flag's default:

```diff
-fs.BoolVar(&o.EnableSCSIDeviceDeletion, "enable-scsi-device-deletion", false, ...)
+fs.BoolVar(&o.EnableSCSIDeviceDeletion, "enable-scsi-device-deletion", true, ...)
```

It was backported through **[#3981](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3981)** into release-1.34 and shipped in **v1.34.11**. This change addresses the shutdown-superblock/same-node restage issue discussed in [#3970](https://github.com/kubernetes-sigs/azuredisk-csi-driver/issues/3970); it is not itself a demonstrated fix for the kernel queue-freeze hang discussed here.

The checked `master` snapshot, [`2eee385b1e8e9eebaff9c103898442a7814f1c40`](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/2eee385b1e8e9eebaff9c103898442a7814f1c40/pkg/azuredisk/azuredisk_option.go#L112), **still defaults to true**. An explicit false flag overrides that code default.

Pinned release evidence:

- [v1.34.10 default false](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/d0e97a639a2c7a47a0a051a35c1b4cf31c186812/pkg/azuredisk/azuredisk_option.go#L103).
- [v1.34.11 default true](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/azuredisk/azuredisk_option.go#L103).

**Upstream v1.34.11 is not proof of the exact source or arguments in an AKS-managed `v1.34.11-2` image.** Obtain the actual image digest, build/source mapping and container arguments before assigning the effective customer setting.

## 3. How the CSI path maps to the reported kernel stacks

In [v1.34.11 NodeUnstage](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/azuredisk/nodeserver.go#L184-L213), the driver invokes `unmountAndInvalidateDevice`. The [Linux implementation](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/azuredisk/azure_common_linux.go#L662-L725) resolves the device, conditionally shuts down the filesystem, unmounts, flushes/invalidates caches, and writes `1` to:

```text
/sys/class/block/<disk>/device/delete
```

The write is synchronous through [the IO handler](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/azureutils/osiohandler.go#L40-L42). Calling it best-effort means a returned error can be logged; it does not make the syscall asynchronous or bound its kernel wait. An RPC deadline or cancellation does not guarantee that this sysfs operation exits.

By contrast, [v1.34.7 NodeUnstage](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/a20b8b4408da7a1f0c213472663bdb59ed16c890/pkg/azuredisk/nodeserver.go#L200-L209) used the earlier mount cleanup path without this proactive deletion.

The reported signatures are:

```text
CSI task:
  sdev_store_delete
    → mutex_lock

Hyper-V SCSI removal task:
  storvsc_remove_lun
    → del_gendisk
      → blk_mq_freeze_queue_wait
```

A plausible shared-resource chain is:

1. Platform-triggered SCSI removal holds the host scan mutex while removing a device.
2. Removal waits for the block queue to freeze/drain.
3. Pending requests cannot make progress because of the old-kernel recovery/queue-kick defect.
4. CSI's concurrent sysfs deletion waits for the same host scan mutex.
5. Other operations requiring scans or removal on that host may also block.

The CSI process may therefore be a **secondary waiter**, not the original holder of the resource preventing progress. Two partial waiting stacks alone do not establish a circular deadlock or prove which patch fixes the specific incident. Full task stacks, the lock owner, device/host correspondence, outstanding I/O and the recovery timeline are needed.

### Why one stuck operation can produce Aborted and DeadlineExceeded errors

CSI [volume locking](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/util/util.go#L134-L159) tracks in-flight operations **per volumeID**. The internal Go mutex protects that set briefly; it is not held across the entire kernel operation.

A stuck request retains the same volume's in-flight ownership, so retries can receive `Aborted`. RPC timeouts can produce `DeadlineExceeded` without interrupting the kernel wait. Broader node-wide blocking requires evidence of shared host/queue/scan contention, not an assumption that all volumes share a long-held Go mutex.

Released code also performs synchronous full-host scans by writing `- - -` to SCSI host scan files during device lookup. Relevant sources: [lookup](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/azuredisk/nodeserver.go#L657-L669) and [scan implementation](https://github.com/kubernetes-sigs/azuredisk-csi-driver/blob/e7d4c553e26c1facea9c8a778bf123ea7ab31d77/pkg/azuredisk/azure_common_linux.go#L110-L123).

## 4. The kernel fix and verified Ubuntu/AKS image mapping

[Linux commit `7205b58702273baf21d6ba7992e6ba15852325f7`](https://github.com/gregkh/linux/commit/7205b58702273baf21d6ba7992e6ba15852325f7), **scsi: core: Run queues for all non-SDEV_DEL devices from scsi_run_host_queues()**, describes a queue-progress failure during removal:

- Requests blocked by SCSI host recovery must be retried after recovery.
- The old queue-running logic skipped devices in some non-online states, including partially removed **SDEV_CANCEL** devices.
- Requests on those devices could remain stranded, hanging device removal.
- The fix runs queues for all devices not already fully deleted (**SDEV_DEL**).

This is strongly consistent with the reported removal/freeze signatures. It is not a substitute for proving the exact wait graph on the affected node.

Canonical's [linux-azure 6.8.0-1069.77 changelog](https://changelogs.ubuntu.com/changelogs/pool/main/l/linux-azure/linux-azure_6.8.0-1069.77/changelog) includes the exact SCSI patch. Official AKS Ubuntu 24.04 VHD notes show:

| Ubuntu 24.04 AKS image | Documented kernel |
|---|---|
| [202607.02.0](https://github.com/Azure/AKS/blob/master/vhd-notes/aks-ubuntu/AKSUbuntu-2404/202607.02.0.txt) | `6.8.0-1059-azure` / package `6.8.0-1059.65` |
| [202610.03.0](https://github.com/Azure/AKS/blob/master/vhd-notes/aks-ubuntu/AKSUbuntu-2404/202610.03.0.txt) | `6.8.0-1070-azure` / package `6.8.0-1070.78` |
| [202610.08.0](https://github.com/Azure/AKS/blob/master/vhd-notes/aks-ubuntu/AKSUbuntu-2404/202610.08.0.txt) | `6.8.0-1070-azure` / package `6.8.0-1070.78` |
| [202610.16.1](https://github.com/Azure/AKS/blob/master/vhd-notes/aks-ubuntu/AKSUbuntu-2404/202610.16.1.txt) | `6.8.0-1071-azure` / package `6.8.0-1071.79` |

Thus **202610.16.1 is a reasonable fixed-image candidate, not an established first or minimum fixed image**: earlier October images already have later kernels than the 1069 fix. The investigation did not establish a claimed `202610.30.1` as the current latest image or its availability for a particular pool.

Use the [supported AKS node-image upgrade workflow](https://learn.microsoft.com/en-us/azure/aks/node-image-upgrade) for the target OS, architecture and pool; verify the running kernel after rollout. Do not substitute a generic manual kernel-package transplant for managed image maintenance.

## 5. What PR #3955 mitigates, and what it does not prove

At the inspected [PR head `5ab1c167728965911177ca1d01ab0c961495d32d`](https://github.com/kubernetes-sigs/azuredisk-csi-driver/tree/5ab1c167728965911177ca1d01ab0c961495d32d), the proposed changes include:

- Node-global SCSI scan mode defaulting to **manual**, with supporting initialization/configuration.
- Removal of blanket host-wide scans from the normal lookup path.
- An explicit scan of the requested data-disk channel/target/LUN only when the device is missing.
- Changes for NVMe namespace rediscovery and missing-device retry behavior.

The purpose includes preventing a device deleted during unstage from being rediscovered before controller detach, reducing late-removal/LUN-reuse hazards and unnecessary scan latency.

**The PR is not a deletion-disablement fix.** Its inspected head retains direct SCSI deletion and removes the existing deletion-option guard. It is not evidence that the specific kernel queue-freeze hang is fixed. The author's [comment](https://github.com/kubernetes-sigs/azuredisk-csi-driver/pull/3955#issuecomment-7330275557) also distinguishes the pre-existing LUN-reuse problem from the earlier deletion change; it should not be paraphrased as admitting that deletion introduced every related issue.

No merge, release-1.34 backport, AKS managed rollout or ETA was established for #3955 at this snapshot. A nonempty GitHub `merge_commit_sha` on an open PR is not proof of a completed merge; check `merged` and `merged_at`.

## 6. Mitigation and recovery guidance

### Preferred: upgrade to a node image containing the kernel fix

Use a canary pool/node first, preserve evidence, validate repeated attach/detach and workload recovery, then roll out using AKS-supported procedures. Do not assume that an image change retroactively repairs already stranded operations without node replacement/reboot.

### Temporary deletion disablement: possible upstream, coordinate for managed AKS

Upstream v1.34.11 supports:

```text
--enable-scsi-device-deletion=false
```

In that version, it skips the corresponding conditional filesystem-shutdown and SCSI-delete operations while retaining unmount/flush handling. This differs from v1.34.10, where false disabled deletion but not shutdown.

For a managed add-on, first confirm the actual binary, effective flag and an AKS-supported override mechanism. Do not recommend an uncoordinated patch to the managed DaemonSet. Disabling deletion may reduce this trigger but reintroduces exposure to the stale-cache/LUN-reuse problems the original change addressed. It does not unblock an already hung kernel operation.

### Do not apply manual scan mode as a standalone generic workaround

Scan mode changes affect node-global discovery. #3955's proposal includes matching targeted-scan logic; changing only the kernel setting while retaining old driver behavior is not the same tested configuration and can affect discovery by other consumers. It may reduce exposure but does not repair the queue-progress defect or release an existing hang.

### A CSI restart is not a guaranteed recovery

An uninterruptible kernel operation can outlive an RPC deadline, and a replacement container does not necessarily free the kernel resource. Capture diagnostics before a support-coordinated node reboot/replacement where feasible. Drain itself may stall on affected volume operations; recovery must account for workload/data safety.

## 7. Why KernelDeadlock=False and Node Ready do not rule this out

Node Problem Detector is rule-based, not an exhaustive kernel lock/queue detector. The upstream [kernel-monitor configuration](https://github.com/kubernetes/node-problem-detector/blob/master/config/kernel-monitor.json) distinguishes temporary hung-task events from specific permanent-condition matches. A generic blocked task may produce a **TaskHung event** without setting **KernelDeadlock=True**. Verify the AKS-deployed NPD rules before applying upstream behavior to a particular cluster.

The [AKS node auto-repair documentation](https://learn.microsoft.com/en-us/azure/aks/node-auto-repair) describes a NotReady/missing-status-based health path and a best-effort reboot/reimage/redeploy sequence. Kubelet can continue reporting Ready while storage syscalls are blocked, so this path may not be triggered. Do not promise that any TaskHung event or storage deadlock automatically causes node repair, or assume a particular recovery strategy is enabled everywhere.

## 8. Support policy and the right standard practice

The [AKS support policy](https://learn.microsoft.com/en-us/azure/aks/support-policies#customer-responsibilities-for-aks-agent-nodes) states that node images older than **90 days** are unsupported. Image age and known kernel fixes should be routine checks for kernel-oriented incidents.

Recommended practice is to request image/kernel/build details early, identify applicable fixes, recommend a supported managed image upgrade with a canary, and continue collecting causal evidence. **Image age is not itself the cause, and the policy is not a reason to dismiss a driver-triggered regression or stop investigation.**

## 9. Evidence needed to close the RCA

1. Actual managed CSI image digest, source/build mapping and effective deletion flag.
2. Exact kernel build, device type and affected SCSI host/LUN/device identities.
3. Full task/goroutine stacks, mutex owner, outstanding block requests and recovery/detach timeline.
4. Correlation between the first occurrence, driver rollout and node-image changes; separate older incidents that predate the proposed trigger.
5. Isolated repeated tests varying deletion behavior on a fixed kernel, then varying the kernel with fixed driver behavior. Suppressing failures by disabling deletion demonstrates a trigger relationship, not necessarily a complete kernel fix.

A suitable summary is:

> The evidence is consistent with the CSI device-deletion change exposing or amplifying a pre-existing SCSI removal hang on affected kernels. The kernel fix addresses queue progress, while the proposed CSI scan changes reduce related race exposure. Upgrade to a supported AKS node image containing the fix, and treat deletion-disablement only as a support-coordinated temporary mitigation until the incident's exact causal chain is verified.

This investigation performed no production configuration changes, driver rollout, node upgrade, reboot or reproduction workload.
