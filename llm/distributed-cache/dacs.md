# DACS (Distributed Azure Cache Service) — component walkthrough

Notes from inspecting a live DACS-enabled AKS cluster (`andy-aks135`,
namespace `dacs-cache-system`) on 2026-07-29. Focus is on what each
workload in the namespace actually does, how they relate to each other,
and where the current bottlenecks are.

> **Latest 2026-12-11 applied change:** [CacheServer migrated to GPU NVMe: revision 7](#cacheserver-migrated-to-gpu-nvme-revision-7-2026-12-11).
> Revision 7 is deployed: one Ready CacheServer now uses verified GPU NVMe hostPath
> with a 100 GiB limit. The model was not restarted; the cache is cold and no new
> performance test was run. Prerequisites still select `accelerator=nvidia`.
>
> **Earlier 2026-12-11 record:** [KAITO-specific GPU selector recommendation and revision 6 outcome](#kaito-specific-gpu-selector-recommendation-and-revision-6-outcome-2026-12-11).
> Revision 6 prepared GPU NVMe. Its recommended KAITO-specific **prerequisite**
> selector remains unapplied; revision 7 applies that selector only to the **Cache CR**.
>
> **Earlier 2026-12-11 record:** [GPU-colocated NVMe prerequisite configuration and execution record](#gpu-colocated-nvme-prerequisites--implementation-record-2026-12-11).
> Revision 4 failed its zero-node hook check; no NVMe was initialized in that attempt.
> Its commands and unexecuted follow-up describe that historical attempt, not the current upgrade procedure.

## What was running

```console
$ kubectl -n dacs-cache-system get all
NAME                                        READY   STATUS    RESTARTS   AGE
pod/cache-sample-0                          1/1     Running   0          27h
pod/cache-server-prereq-6kndn               1/1     Running   0          25m
pod/cache-server-prereq-7h86n               1/1     Running   0          2d
pod/cache-server-prereq-9psjw               1/1     Running   0          47h
pod/cache-server-prereq-9z9qd               1/1     Running   0          45m
pod/cache-server-prereq-hv6h2               1/1     Running   0          93m
pod/cache-server-prereq-jcxlj               1/1     Running   0          47h
pod/cache-server-prereq-kr8n5               1/1     Running   0          2d
pod/cache-server-prereq-q48pp               1/1     Running   0          17h
pod/cache-server-prereq-thlv9               1/1     Running   0          24h
pod/cache-server-prereq-xl7vz               1/1     Running   0          2d
pod/cache-server-prereq-xvlcx               1/1     Running   0          17h
pod/tachyon-cache-manager-cb4745548-tmmkf   1/1     Running   0          27h

NAME                                            TYPE        CLUSTER-IP     PORT(S)
service/cache-sample                            ClusterIP   None           9065/TCP,9096/TCP   # headless
service/cache-sample-discovery                  ClusterIP   10.0.150.137   9065/TCP
service/tachyon-cache-manager-metrics-service   ClusterIP   10.0.8.14      8443/TCP
service/tachyon-cache-webhook-service           ClusterIP   10.0.32.198    443/TCP

NAME                                 KIND         DESIRED   READY   NODE SELECTOR
daemonset.apps/cache-server-prereq   DaemonSet    4         4       karpenter.sh/nodepool=kaito
statefulset.apps/cache-sample        StatefulSet  1         1       -
deployment.apps/tachyon-cache-manager Deployment  1         1       -
```

Three distinct roles: **data plane**, **node bootstrap**, **control plane**.

## 1. `cache-sample-0` — the actual cache backend (data plane)

- Kind: **StatefulSet** `cache-sample` (`replicas=1`)
- Services:
  - `cache-sample` — headless (`ClusterIP: None`), ports `9065/TCP` and `9096/TCP`
  - `cache-sample-discovery` — regular `ClusterIP` on `9065/TCP`, used by clients to bootstrap the server list
- **Scheduling constraints** (from the STS `spec.template.spec`):
  - `nodeAffinity requiredDuringScheduling: karpenter.sh/nodepool In [kaito]`
    — the cache backend can **only** land on the kaito (GPU inference)
    nodepool. It cannot run on any other pool.
  - `podAntiAffinity requiredDuringScheduling: app=cacheserver, topologyKey=kubernetes.io/hostname`
    — at most one `cache-sample-*` pod per node. Scaling replicas requires
    at least the same number of kaito nodes.
  - `tolerations: [{operator: Exists}]` — tolerates every taint
    (including whatever kaito uses to keep non-GPU workloads off).
- **Storage**: `hostPath: /var/lib/ssd/cacheserver` with `type: Directory`.
  The directory must **already exist** on the node, i.e. the
  `cache-server-prereq` DS must have finished its NVMe RAID0 setup on
  that node before the STS pod can Ready. Without an NVMe-provisioned
  kaito node, the pod fails with `FailedMount`.
- Current placement: the sole kaito node in the cluster
  (`aks-ws151843db6-36714139-vmss000000`).

This is the Tachyon cache server that every `dacs_client` connects to.
The client-side config (auto-generated in each workload pod) points at:

```
cacheServerDiscoveryEndpoint  cache-sample-discovery.dacs-cache-system.svc.cluster.local
cacheServerPort               9065
cacheEnableRemote             true
```

and `ConnectionManager` then resolves the list to
`cache-sample-0.cache-sample.dacs-cache-system.svc.cluster.local` via the
headless service. Every one of the `phi-4-cache-*` inference pods measured
in [`enable-dacs-in-kaito-workspace.md`](./enable-dacs-in-kaito-workspace.md)
reports its warm-path `Samples=433 from Cache` against exactly this pod.

Single-replica STS = **the current throughput/HA bottleneck**. The client
config already advertises `HashingStrategy=ConsistentHashing`, so scaling
the STS out is a config change on the CR / STS, not a client migration.

## 2. `cache-server-prereq-*` — per-node NVMe bootstrap DaemonSet

- Kind: **DaemonSet** `cache-server-prereq`
- `nodeSelector: karpenter.sh/nodepool=kaito` (only the GPU inference nodepool)
- Toleration: `karpenter.sh/disrupted:NoSchedule op=Exists`
- Main container: `mcr.microsoft.com/azurelinux/base/core:3.0` running
  `sleep infinity` — pure pause once init finishes
- All the real work happens in the **initContainer** `nvme-raid-setup`:
  - `hostPID: true` + `privileged: true`
  - `nsenter -t 1 -m -u -i -n -p -- /bin/bash` to run inside the **host**
    mount/util namespaces
  - Installs `mdadm` + `e2fsprogs` if missing
  - Enumerates `/dev/nvme*n*`, skips: partitions, RAID members, mounted
    devices (catches OS disk), devices with existing signatures
  - Single unused NVMe → `mkfs.ext4 -L tachyon-cache` and mount directly
  - Multiple unused NVMe → `mdadm --create /dev/md0 --level=0` RAID0,
    then `mkfs.ext4 -L tachyon-cache`
  - Mounts at `/var/lib/ssd/cacheserver`, `chmod 0777`
  - Persists via `/etc/mdadm/mdadm.conf` and an `/etc/fstab` entry
    (`LABEL=tachyon-cache … ext4 defaults,noatime,nofail 0 2`)
  - On failure, emits a `Warning` Event to the K8s API (`reason=NVMeSetupFailed`)
    against the Node object

### Why 11 pods when `DESIRED=4`

The DaemonSet controller reports `DESIRED=4 CURRENT=4 READY=4`, but there
are 11 `Running` pods spread across 11 different kaito-pool GPU nodes.
That gap is karpenter node rotation churn — the controller's `desired`
count doesn't line up with the number of nodes currently matched by the
selector because karpenter is disrupting/replacing kaito-pool nodes
frequently. Functionally every kaito-pool GPU node has exactly one live
prereq pod that already did the NVMe RAID0 setup.

### How the DS ties into the cache STS

The prereq DS is the hard prerequisite for `cache-sample-0` being able
to start on a given node. The STS itself has a `hostPath` volume at
`/var/lib/ssd/cacheserver` with `type: Directory`, so kubelet refuses
to mount it if that path doesn't exist. The DS is what creates it:

```
cache-server-prereq DS (per kaito node)
    initContainer nvme-raid-setup
        nsenter -> host mount namespace
        mdadm --create /dev/md0 --level=0 (NVMe RAID0)
        mkfs.ext4 -L tachyon-cache
        mount /var/lib/ssd/cacheserver
            |
            v
cache-sample-0 (STS) can now hostPath-mount /var/lib/ssd/cacheserver
        `-- kaito nodepool nodeAffinity + one-per-node antiAffinity
            makes sure it lands on exactly such a node
```

Earlier drafts of this doc (before the STS spec was inspected) said the
NVMe RAID0 volumes were pre-provisioned but idle and that `cache-sample`
ran on a different pool. That was wrong — the STS is already pinned to
kaito and the hostPath is already wired into `/var/lib/ssd/cacheserver`,
so the RAID0 is being consumed today, not sitting idle. The mistake came
from looking at a stale node name from a previous karpenter generation.

## 3. `tachyon-cache-manager-cb4745548-tmmkf` — the control plane

- Kind: **Deployment** `tachyon-cache-manager` (1 replica)
- Services:
  - `tachyon-cache-manager-metrics-service:8443` — metrics / health
  - `tachyon-cache-webhook-service:443` — mutating webhook endpoint
- 5 historical ReplicaSets (`5966466b5`, `6c5c78bc5c`, `779cbdbcf7`,
  `c44b74494`, `cb4745548`) all at 0 replicas — image has rolled 5 times;
  the current version is 27h old

Two responsibilities:

**a) Reconcile the `caches.storage.azure.com` CR.** When KAITO (or any
other controller) creates a `Cache` CR that describes a blob source and
caching policy, this controller renders that into the `cache-sample`
StatefulSet, its services, and the auto-generated client config. This is
why the KAITO workspace controller had to be granted RBAC on
`caches.storage.azure.com` in the sibling
[`enable-dacs-in-kaito-workspace.md`](./enable-dacs-in-kaito-workspace.md)
walkthrough.

**b) MutatingWebhook injection.** Pods labeled with
`dacs.azure.com/inject` (or whatever the current DACS mutation label is)
get the DACS client mounted in:

- an image volume `cache-client` pointing at
  `hariazstortest.azurecr.io/dacs-client:20260714.10` (an OCI image mounted
  read-only via the K8s `image` volume type)
- Storage-Intercept environment variables that tell libc/libcurl overlays
  to route Azure Blob API calls through the cache
- a `projected` token with audience `api://AzureADTokenExchange` for
  Workload Identity (so the cache client can hit the storage account
  under the workload's identity, not a shared key)

In the inference pods that produced the 3× speedup data, the injected
volumes were:

```json
[
  {"emptyDir":{"medium":"Memory"},"name":"dshm"},
  {"image":{"pullPolicy":"IfNotPresent",
            "reference":"hariazstortest.azurecr.io/dacs-client:20260714.10"},
   "name":"cache-client"},
  {"name":"azure-identity-token","projected":{"sources":[
     {"serviceAccountToken":{"audience":"api://AzureADTokenExchange",
                             "expirationSeconds":3600,
                             "path":"azure-identity-token"}}]}}
]
```

None of that is in the KAITO workspace spec — it's all injected by this
webhook.

## Relationship diagram

```
                    ┌─────────────────────────────┐
                    │  tachyon-cache-manager       │  control plane
                    │  Deployment (1 replica)     │
                    │  - reconciles Cache CR      │
                    │  - MutatingWebhook          │  ──▶ injects
                    │    (tachyon-cache-webhook-  │      dacs-client image
                    │     service:443)            │      volume + SI env +
                    │  - metrics (:8443)          │      WI token into
                    └──────────────┬──────────────┘      workload pods
                                   │
                                   │ creates / owns
                                   ▼
                    ┌─────────────────────────────┐
                    │  cache-sample (STS x1)       │  data plane
                    │  cache-sample-0             │  ◀── phi-4-cache-* pods
                    │                             │      via dacs_client
                    │  Headless svc  :9065/:9096  │      Storage-Intercept
                    │  Discovery svc :9065        │      (ConsistentHashing)
                    └─────────────────────────────┘

                    ┌─────────────────────────────┐
                    │  cache-server-prereq (DS)    │  node bootstrap
                    │  kaito nodepool only        │
                    │  privileged + hostPID       │  ─── nsenter host ns
                    │  initContainer:             │      to build RAID0 on
                    │  - detects unused NVMe      │      /dev/nvme*n*,
                    │  - RAID0 via mdadm         │      mkfs.ext4,
                    │  - mkfs.ext4 -L tachyon-   │      mount at
                    │    cache                   │      /var/lib/ssd/
                    │  - persist to fstab        │      cacheserver
                    │  main: sleep infinity      │
                    │                            │   consumed by
                    │                            │   cache-sample-0 via
                    │                            │   hostPath
                    └─────────────────────────────┘
```

## Observations and recommendations

1. **`cache-sample` is a single-replica STS and every inference pod hits
   it.** The 3× warm-cache speedup measured in the sibling doc came from
   this one pod serving 3 clients simultaneously. Under HPA burst
   (10+ concurrent replicas coming up at once) it will be the
   throughput bottleneck. `ConsistentHashing` is already the client
   strategy — scaling the STS out to 2–3 replicas requires only a CR /
   STS edit, no client-side migration.
2. **NVMe RAID0 volumes on kaito nodes are consumed by `cache-sample-0`
   via `hostPath`.** The STS is pinned to `karpenter.sh/nodepool=kaito`
   with a one-per-node anti-affinity and mounts `/var/lib/ssd/cacheserver`
   directly. That means:
   - Scaling `cache-sample` beyond 1 replica requires ≥N kaito nodes
     with a healthy prereq DS run on each.
   - Losing the prereq DS (e.g. it crashes before mounting) on a node
     that's about to host `cache-sample-0` blocks the STS pod at
     `FailedMount`.
   - Karpenter disrupting the current kaito node forces the STS to
     reschedule to another kaito node where the prereq DS has already
     finished — there's a rescheduling latency budget here.
3. **`tachyon-cache-manager` is a single-replica Deployment sitting on
   the critical path** for pod admission (webhook) and Cache-CR
   reconcile. If it goes down or its serving cert lapses, new workload
   pods will start **without** the `cache-client` image volume and the
   DACS env vars, and silently degrade to raw Azure Blob (or, worse, HF
   Hub). This is the exact "silent HF fallback" failure mode documented
   in [`enable-dacs-in-kaito-workspace.md`](./enable-dacs-in-kaito-workspace.md).
   Production posture should be:
   - `replicas>=2` with leader election on the reconciler side
   - PDB with `maxUnavailable=1`
   - cert-manager rotation for the webhook serving cert (or short-lived
     CAs pushed by the chart)
   - a KAITO-side readiness probe that verifies "webhook applied its
     mutation" before reporting `KVCacheReady=True`
4. **The webhook is the reason KAITO's spec is so clean.** Nothing in a
   KAITO `Workspace` mentions the DACS client image, the token audience,
   or the SI env vars — they're all mutated in at admission time by
   `tachyon-cache-webhook-service`. That's a nice separation, but it
   also means troubleshooting starts with "did the webhook fire?" — see
   the verification snippets in the sibling doc.

## Consumer contract — how a workload actually opts in

Every workload that wants to use DACS must mount the `dacs-client` image
volume. Concretely a running `phi-4-cache-*` pod looks like this (only the
DACS-relevant bits shown — everything else is unchanged from a normal
vLLM inference pod):

```yaml
spec:
  volumes:
    # 1. The dacs-client, delivered as an OCI image volume (K8s 1.31+ beta,
    #    1.33 GA, requires the ImageVolume feature gate on kubelet).
    - name: cache-client
      image:
        reference: hariazstortest.azurecr.io/dacs-client:20260714.10
        pullPolicy: IfNotPresent
    # 2. Workload-identity federated token for cache -> Azure Blob auth.
    - name: azure-identity-token
      projected:
        sources:
          - serviceAccountToken:
              audience: api://AzureADTokenExchange
              expirationSeconds: 3600
              path: azure-identity-token

  containers:
    - name: phi-4-cache
      volumeMounts:
        - name: cache-client
          mountPath: /opt/cache-client
          readOnly: true                # image volumes are ALWAYS read-only
        - name: azure-identity-token
          mountPath: /var/run/secrets/azure/tokens
          readOnly: true
      env:
        # --- Where to reach the cache (data plane) ---
        - name: CACHE_DISCOVERY_URL
          value: cache-sample-discovery.dacs-cache-system.svc.cluster.local
        - name: CACHE_SERVER_PORT
          value: "9065"

        # --- Storage account this workload wants to read ---
        - name: AZURE_STORAGE_ACCOUNT_NAME
          value: harikaito

        # --- vLLM / RunAI Streamer wiring: tell the streamer to load
        #     the DACS interception .so out of the image volume ---
        - name: RUNAI_STREAMER_CACHE_ENABLED
          value: "true"
        - name: RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED
          value: "true"
        - name: RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_LIB
          value: /opt/cache-client/usr/local/lib/python3.10/dist-packages/dacs_client/libStorageDirect.so

        # --- Workload Identity for the cache to fetch blobs on
        #     behalf of this pod's SA ---
        - name: AZURE_CLIENT_ID
          value: <workload-identity-client-id>
        - name: AZURE_TENANT_ID
          value: <tenant-id>
        - name: AZURE_FEDERATED_TOKEN_FILE
          value: /var/run/secrets/azure/tokens/azure-identity-token
        - name: AZURE_AUTHORITY_HOST
          value: https://login.microsoftonline.com/
```

The user does **not** hand-write any of this — the
`tachyon-cache-webhook-service` MutatingWebhook (see §3 above) injects
the `cache-client` volume, the `azure-identity-token` projection, and all
the env vars at admission time based on a pod label (e.g.
`dacs.azure.com/inject: "true"`). What the user *does* have to do is:

1. Add the DACS mutation label to the pod / template.
2. Bind the workload's ServiceAccount to a Workload Identity that has
   `Storage Blob Data Reader` on the target storage account
   (`harikaito` here).
3. Use a model loader that understands the DACS interception library
   (currently RunAI Streamer, i.e. vLLM's `--load-format=runai_streamer`).

### Why an `image` volume specifically

The `dacs-client` is a plain OCI image published to ACR
(`hariazstortest.azurecr.io/dacs-client:20260714.10`). Kubernetes 1.31
introduced the `image` volume source (beta, GA in 1.33) which pulls an
OCI image via the container runtime and exposes its rootfs to the pod
as a **read-only** volume, mounted at `/opt/cache-client` in this case.
Compared to the alternatives, this buys DACS several properties:

- **No init container, no sidecar.** No extra pod-startup latency, no
  extra container to manage lifecycles for. The volume is just there
  from the moment the main container starts.
- **No baking `dacs_client` into every model image.** Kaito, HuggingFace
  TGI, custom vLLM images … none of them need to know DACS exists at
  build time. The webhook adds it at admission time.
- **Independent lifecycle from the workload image.** Rolling out a new
  DACS client (`:20260714.10` → `:20260801.1`) is a webhook config change
  + pod restart, not a rebuild of every inference image.
- **Read-only by design.** The volume is mounted `readOnly: true` (the
  image-volume spec enforces this anyway), so nothing in the workload can
  tamper with the interception library. The vLLM process can only load
  the `.so` and use it.
- **Same pull machinery as normal images.** Uses the node's kubelet image
  pull secrets, same registry credentials, same containerd cache. Nothing
  bespoke about registry auth.
- **Content addressable / signable.** Because it's an OCI image, it can
  be pinned by digest and cosigned/attested in a normal SLSA/sigstore
  pipeline. No cluster-scoped file distribution or DaemonSet-based
  bootstrap needed.

### What the mount actually contains

`/opt/cache-client` is the full rootfs of the `dacs-client` image. The
pieces the workload consumes:

- `/opt/cache-client/usr/local/lib/python3.10/dist-packages/dacs_client/libStorageDirect.so`
  — the C++ interception library. RunAI Streamer is pointed at this via
  `RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_LIB`, `dlopen`s it, and from
  that point on every Azure Blob GET/READ the streamer would issue goes
  through the DACS `StreamingClient` → `ConnectionManager` → cache-pool
  code path instead of straight to `*.blob.core.windows.net`.
- The `dacs_client` Python package (also under `dist-packages/`) —
  provides the `BlobSiWrapper` that generates `/tmp/storageIntercept.<pid>.config`
  at process startup, populates `storagePath`, `cacheServerDiscoveryEndpoint`,
  `cacheEnableRemote`, `HashingStrategy=ConsistentHashing`, etc. from
  the `CACHE_DISCOVERY_URL` / `CACHE_SERVER_PORT` / `AZURE_*` env vars.

All of the `AISC_CTR:INFO|StorageIntercept|...` and
`AISC_CTR:INFO|StorageCommon|ConnectionManager.cpp:...` log lines you see
in the inference pod logs come from this `.so` — they're the ground
truth for `Samples=N from Cache` / `Samples=M from Remote` that drove
the cold-vs-warm cache measurements in
[`enable-dacs-in-kaito-workspace.md`](./enable-dacs-in-kaito-workspace.md).

### End-to-end flow when a workload starts

1. User creates a KAITO `Workspace` (or a plain pod with the DACS label).
2. Admission goes through the API server → `tachyon-cache-webhook-service`.
   The webhook mutates the pod spec to add the `cache-client` image
   volume, the `azure-identity-token` projection, the `volumeMounts`,
   and the RunAI Streamer + Workload Identity env vars.
3. kubelet on the target node pulls `hariazstortest.azurecr.io/dacs-client:20260714.10`
   via containerd (same path as any other image) and mounts its rootfs
   read-only at `/opt/cache-client`. The workload's `phi-4-cache` main
   container starts.
4. vLLM sees `--load-format=runai_streamer` (or the KAITO controller has
   set `load_format=runai_streamer` on its behalf).
5. RunAI Streamer honours `RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_ENABLED=true`
   and `dlopen`s `libStorageDirect.so` out of the image volume.
6. `BlobSiWrapper` runs, generates the SI config, discovers the cache
   pool via `cache-sample-discovery.dacs-cache-system.svc:9065`, gets
   back `cache-sample-0.cache-sample.dacs-cache-system.svc:9065`.
7. Streamer issues "blob GET" — the SI shim rewrites it into a request
   against `cache-sample-0` on port 9065. Cache hit → served locally.
   Cache miss → cache pod uses `azure-identity-token` (workload identity
   federated exchange) to fetch from `harikaito.blob.core.windows.net`,
   populates the cache, streams to the client. Both paths are labelled
   in the shutdown latency histogram (`from Cache` vs `from Remote`).

### If any piece is missing

- **No image volume mounted at `/opt/cache-client`** → `dlopen` of the
  `.so` fails, RunAI Streamer falls back to raw Azure Blob (or, if the
  KAITO controller silently rewrites `--load-format` to `auto`, to HF
  Hub). This is the exact "silent HF fallback" mode called out in the
  sibling doc's *Red flags* section.
- **`RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_LIB` unset** → the library
  is on disk but never loaded. Loader goes straight to Azure Blob.
- **`azure-identity-token` projection missing** → cache pod's remote
  fetch path fails with 401/403 the first time a miss falls through to
  Azure Blob, and the whole workload wedges on the cold-cache path.
- **`ImageVolume` feature gate off on kubelet** (K8s <1.31 or gate
  disabled) → API server accepts the pod spec but kubelet refuses to
  mount the volume, pod stuck in `ContainerCreating`. Node must be on
  K8s 1.31+ with the gate enabled (default in 1.33).

## Failure case study — `cache-sample-0` in ImagePullBackOff (2026-07-29)

Caught a live example of the exact silent-degradation mode called out
above. `phi-4-cache-kdf7k-0` had DACS fully injected on the client side
but still loaded weights straight from Azure Blob — because the cache
backend was down.

### Symptom on the client side

Model load time jumped back to the cold-cache range even though the
cache was "supposed to be warm":

```text
Loading safetensors using Runai Model Streamer: 100% Completed | 194/194 [00:09<...]
StreamingClient.cpp:LogDownloadLatencyStatsInner:
  Download latencies (ms) from Remote MountName= Samples=252 Min=263 Max=4267 Avg=1285 P50=1013 P95=3090
  Download latencies (ms) from Remote MountName= Samples=426 Min=202 Max=4267 Avg=1127 P50=929  P95=2824
Model loading took 7.17 GiB memory and 14.262235 seconds
```

Key signal: **`Samples=426 from Remote`, zero `from Cache`.** Compare
against the warm baseline in
[`enable-dacs-in-kaito-workspace.md`](./enable-dacs-in-kaito-workspace.md)
(`Samples=433 from Cache`, `0 from Remote`, 4.2–4.6 s). The 14.26 s load
time is even a bit worse than the original cold measurement because
now *no* client is populating the cache either — there's literally no
cache pod to write to.

### The pod's DACS wiring was fine

All the mutations were in place:

- `cache-client` image volume mounted at `/opt/cache-client`
- `RUNAI_STREAMER_EXPERIMENTAL_AZURE_CACHE_LIB` pointed at the right `.so`
- `CACHE_DISCOVERY_URL=cache-sample-discovery.dacs-cache-system.svc.cluster.local`
- Workload Identity token projected at `/var/run/secrets/azure/tokens/`

SI startup logs even confirm the client thought it was going to use the
cache:

```text
BlobSiWrapper.cpp:generate_si_config(214): distributed cache enabled (port=9065)
ConnectionManager.cpp:ConnectionManager(144): Cache server discovery is enabled
```

### Where it fell over

~5 ms later the client couldn't reach the discovery endpoint:

```text
ConnectionManager.cpp:CreateSocketAndConnect(622):
  Connection timed out or socket not writable for
  hostname=cache-sample-discovery.dacs-cache-system.svc.cluster.local
ConnectionManager.cpp:FetchLatestCacheServers(922):
  Couldn't create server connection for fetching cache servers
ConnectionManager.cpp:ConnectionManager(148):
  Failed to fetch the cache servers from endpoint ...
  Cache client will start with empty server list and
  rely on background discovery.
```

StreamingClient then continued setup with an *empty server list* and
initialised `BlobClient` with the pod's Workload Identity:

```text
BlobAuthTokenProvider: Successfully fetched access token via WorkloadIdentityCredential
BlobClient(114): Initialized blob client ... authType=2 ...
StreamingClient(188): StreamingClient initialized ... enableRemoteWrite=true ...
```

From that point on, every safetensors read went straight to
`harikaito.blob.core.windows.net` via the WI-authenticated `BlobClient`.
No HF Hub fallback — the `runai_streamer` loader was still active, it
just bypassed the cache tier entirely.

### Root cause on the cache side

```console
$ kubectl -n dacs-cache-system get po
NAME             READY   STATUS         RESTARTS   AGE
cache-sample-0   0/1     ErrImagePull   0          3m30s

$ kubectl -n dacs-cache-system get endpoints cache-sample cache-sample-discovery
NAME                     ENDPOINTS   AGE
cache-sample                         2d3h      # empty
cache-sample-discovery               2d3h      # empty

$ kubectl -n dacs-cache-system describe po cache-sample-0
  Warning  Failed  ...  Failed to pull image
    "tachyontestacr.azurecr.io/cache-server:20260724.17":
    ... 401 Unauthorized
```

The `cache-sample` StatefulSet had been rolled to a new image tag
`tachyontestacr.azurecr.io/cache-server:20260724.17`, but the cluster
doesn't have credentials for `tachyontestacr.azurecr.io` (the previously
working image was on `hariazstortest.azurecr.io`). kubelet loops on
`ErrImagePull` → `ImagePullBackOff`, the pod never reaches Ready, the
headless service and the discovery service both keep an empty endpoint
list, and every DACS client in the cluster silently falls back to
direct blob reads.

### End-to-end path this pod actually took

```
phi-4-cache-kdf7k-0 (vLLM --load-format=runai_streamer)
       |
       | dlopen /opt/cache-client/.../libStorageDirect.so   OK
       |
       +-- cache-sample-discovery.dacs-cache-system.svc:9065
       |         `-- X  connect timeout (endpoint empty)
       |
       |  (StreamingClient continues in remote-only mode)
       v
  BlobClient (WorkloadIdentity -> api://AzureADTokenExchange
              -> Azure AD -> Storage Blob Data Reader)
       |
       v
  https://harikaito.blob.core.windows.net/...   194 files, 426 GETs
       |
       v
  vLLM model weights loaded (14.26 s, 100% Azure Blob egress)
```

### Why this is the *silent* fallback

- Pod is `Running / Ready` — no alarm at the workload level.
- Load time is 3× the warm baseline but only 15–20% worse than a legit
  cold-cache load. Easy to miss unless you're watching the histogram.
- Zero `from Cache` samples is the *only* immediate signal, and it lives
  in the client's shutdown log, not in Prometheus.
- Workload Identity path works, so the storage account still serves
  reads happily — you just pay full egress every pod start.

### Detection & remediation

What to check when a workload "looks slow":

```bash
# 1. is the cache backend actually up?
kubectl -n dacs-cache-system get po,endpoints cache-sample cache-sample-discovery

# 2. did the client find a server?
kubectl logs <workload-pod> | grep -E "ConnectionManager|FetchLatestCacheServers" | head

# 3. what's the from-Cache / from-Remote split at shutdown?
kubectl logs <workload-pod> | grep 'Download latencies'
```

Remediation for this specific incident:

1. Fix `cache-sample` STS image: either revert the tag to the previously
   working `hariazstortest.azurecr.io/cache-server:*`, or attach an
   `imagePullSecret` for `tachyontestacr.azurecr.io` on the STS's
   ServiceAccount.
2. Wait for `cache-sample-0` Ready → endpoints populate.
3. Running client pods **don't need to restart** — `ConnectionManager`
   runs `background discovery` every 300 s and will pick up the new
   endpoint automatically. But this only helps *future* reads; the model
   is already loaded, so the cold-path cost on the already-running pod
   can't be recovered until the pod restarts.

### Follow-ups to prevent it next time

- Add a PrometheusRule: alert if `cache-sample-*` pods have `ready==0`
  for > 5 min, or if `cache-sample-discovery` endpoints are empty.
- Add a KAITO controller readiness gate that scrapes
  `Samples=... from Cache` on the first pod after `KVCacheReady=True` and
  refuses to mark the workspace Healthy if `Cache==0 && Remote>0`.
- Pin the cache backend image to a specific ACR the cluster already has
  a working pull secret for; block silent tag changes behind
  code review.

## `ModelMirror` — the origin blob layer in front of HF Hub

A lot of confusion around "is the cache warm?" comes from mixing up two
different backends. This section separates them.

### What it is

`ModelMirror` is a **cluster-scoped Kaito CRD** (`kaito.sh/v1alpha1`) that
pre-fetches a HuggingFace (or OCI) model into cluster-local persistent
storage, and exposes it as a **stable, auth-controlled blob URI** for later
Workspace / InferenceSet runs. Think "in-cluster mirror of HF Hub."

How the reconcile loop works, roughly:

1. Kaito controller creates a one-shot download `Job` in
   `spec.jobNamespace`, using `spec.serviceAccountName` for HF token /
   Azure workload identity.
2. Job pulls the model from `spec.source.registry` + `modelID`.
3. Bytes land in a PVC provisioned from `spec.storage.storageClassName`
   (on `andy-aks135` this is `blob-harikaito` → Azure Blob account
   `harikaito`).
4. On success: `status.phase=Ready`, `status.modelPath` becomes the path
   vLLM / RunAI Streamer reads from.

### Where it sits vs DACS

With DACS enabled the full read path is:

```text
vLLM (--load-format=runai_streamer)
   → RunAI Streamer
      → libStorageDirect.so (DACS client)
         → cache-sample-0 (DACS cache, host-path SSD)
            → (miss) ModelMirror blob PVC = harikaito.blob.core.windows.net/...
               → (miss) HuggingFace Hub   ← only during ModelMirror initial pull
```

Two distinct backends, both fronting HF:

| Layer | What it stores | Populated by | Consumed as |
|---|---|---|---|
| **ModelMirror** | HF snapshot on Azure Blob PVC (`storageClassName: blob-harikaito`, path `/models/<org>/<model>`) | one-shot Job at ModelMirror create time | RunAI Streamer's **origin URI** — shows up as `from Remote` in the DACS histogram |
| **DACS `cache-sample-0`** | on-disk block cache (`/var/lib/ssd/cacheserver`) | lazily by client I/O (first miss → fetch → store) | RunAI Streamer via `libStorageDirect.so` — shows up as `from Cache` in the DACS histogram |

**⚠️ `ModelMirror.status.phase=Ready` does *not* imply the DACS cache is
warm.** All it guarantees is that the origin blob is populated. If
`cache-sample-0` has been pending, restarted, or its host-path SSD was
wiped (e.g. Karpenter replaced the node), the next inference pod is
back on the cold path even if `ModelMirror` reported `Ready` days ago.
See [`dacs-test-result.md`](./dacs-test-result.md) for a concrete
cold-path observation with `ModelMirror` already Ready for 2 days.

### `kubectl` cookbook

`ModelMirror` is cluster-scoped, so no `-n` needed:

```bash
# List everything
kubectl get modelmirror
kubectl get mm                              # short name
kubectl get modelmirror -o wide

# Detail on one CR
kubectl describe modelmirror <name>
kubectl get modelmirror <name> -o yaml

# Compact JSON summary of what matters
kubectl get modelmirror -o json | jq '.items[] | {
  name: .metadata.name,
  model: .spec.source.modelID,
  registry: .spec.source.registry,
  storageClass: .spec.storage.storageClassName,
  size: .spec.storage.size,
  jobNs: .spec.jobNamespace,
  sa: .spec.serviceAccountName,
  phase: .status.phase,
  modelPath: .status.modelPath,
  lastDownload: .status.lastDownloadTime,
  ready: (.status.conditions[]? | select(.type=="Ready") | .status)
}'

# CRD schema — useful for authoring new mirrors
kubectl explain modelmirror.spec --recursive
kubectl get crd modelmirrors.kaito.sh -o yaml

# Backing PVC + downloader Job
kubectl get pvc -A | grep -i mirror
kubectl get job -A | grep -i mirror         # in spec.jobNamespace
kubectl -n <jobNs> logs job/<mirror-download-job>
```

Example from `andy-aks135` today:

```console
$ kubectl get modelmirror
NAME     MODEL                            PHASE   AGE
172f34   microsoft/phi-4-mini-instruct    Ready   2d
8deac4   qwen/qwen2.5-coder-7b-instruct   Ready   2d16h
```

`172f34` key spec + status:

```yaml
spec:
  mode: Managed
  jobNamespace: default
  serviceAccountName: vllm-sa
  source:
    registry: huggingface
    modelID: microsoft/phi-4-mini-instruct
  storage:
    storageClassName: blob-harikaito       # → Azure Blob account 'harikaito'
    size: 87Gi
status:
  phase: Ready
  modelPath: /models/microsoft/phi-4-mini-instruct
  lastDownloadTime: 2026-07-29T07:15:34Z
  conditions:
    - type: StorageReady   status: True   reason: PVCBound
    - type: Ready          status: True   reason: DownloadSucceeded
```

### How a Workspace opts in

Set `Workspace.spec.inference.preset.name` to a model ID that has a Ready
`ModelMirror`. The Kaito controller matches by `spec.source.modelID`,
mounts the ModelMirror's PVC into the inference pod, and rewrites the
vLLM launch to read from `status.modelPath`. If no matching ModelMirror
exists, vLLM falls back to `huggingface_hub.snapshot_download()` and
pays the HF Hub round-trip per pod — which also **bypasses DACS entirely**
unless `--load-format=runai_streamer` is being used.

## GPU-colocated NVMe prerequisites — implementation record (2026-12-11)

**Outcome: configuration applied, but Helm revision 4 failed; no NVMe was
initialized.** This section records a separate, newer installation using
Helm release `workspace` in namespace `kaito-workspace`. It does not replace
the July observations above: the current prerequisite DaemonSet is named
`dacs-prereq`, and the existing CacheServer still runs on a CPU node with
ephemeral storage, not GPU-local NVMe.

### Scope and disk-safety boundary

For GPU-colocated DACS, run the prerequisite only on the reviewed GPU nodes
that will actually host the DACS NVMe cache. It need not run on every GPU
node. Its node selector and tolerations are independent of the CacheServer
and controller scheduling settings.

Disabling `localCSIDriver.useLocalCSIDriver` removes local CSI components
**for the entire Helm release**, not just GPU nodes. Check all consumers
before doing so. This does not migrate or erase existing local CSI data,
and it does not automatically make previously used disks eligible for DACS.

The pinned prerequisite script is privileged and scans whole NVMe devices:

- One eligible disk is formatted with `mkfs.ext4 -F`; multiple eligible
  disks are assembled into a new RAID0 array and formatted. This can destroy
  data; review disk ownership, signatures, mounts, RAID membership, PV/PVC
  dependencies, and obtain explicit initialization authorization first.
- Devices with existing signatures, direct mounts, or RAID membership are
  generally skipped. Do not wipe them merely to get a successful rollout.
- An already-mounted target causes an early successful exit without checking
  its backing device. Likewise, **no eligible disks can return success
  without creating an NVMe mount**. A Ready prerequisite Pod alone is not
  proof of usable NVMe.
- Before a CacheServer hostPath rollout, verify the real host mount at
  `/var/lib/ssd/cacheserver`, backing device/filesystem, and free capacity.
  A directory existing on the OS disk is not sufficient and can lead to
  OS-disk fallback. Use approved host access to inspect `findmnt -T
  /var/lib/ssd/cacheserver`, `lsblk -f`, and `df -hT`; confirm the path is
  the intended NVMe/RAID mount rather than just a directory under `/`.

**The enabled DaemonSet can initialize disks as soon as a matching node
appears.** Review disks before adding a matching label or changing the
selector, not after a Pod starts.

### 1. Back up and verify the installed release and chart

The commands below are reusable examples with private paths replaced by
placeholders; do not copy credentials, raw values, manifests, or private
controller environment values into a public report.

```bash
export KUBECONFIG='<private-kubeconfig-path>'
umask 077
mkdir -p ./private-dacs-backup
helm list --namespace kaito-workspace --all
helm history workspace --namespace kaito-workspace \
  > ./private-dacs-backup/history.txt
helm get values workspace --namespace kaito-workspace -o yaml \
  > ./private-dacs-backup/user-values.yaml
helm get values workspace --namespace kaito-workspace --all -o yaml \
  > ./private-dacs-backup/all-values.yaml
helm get manifest workspace --namespace kaito-workspace \
  > ./private-dacs-backup/manifest.yaml
helm get hooks workspace --namespace kaito-workspace \
  > ./private-dacs-backup/hooks.yaml
kubectl get pv -o yaml > ./private-dacs-backup/pv.yaml
kubectl get pvc -A -o yaml > ./private-dacs-backup/pvc.yaml
kubectl get nodes --show-labels > ./private-dacs-backup/nodes.txt
```

Also snapshot the live Cache/Workspace desired configuration, controllers,
webhook rules, Pod identities/restart counts, and storage registrations.
Inspect PV drivers and all direct/local storage consumers, not just PVC
names. This execution found 13 Blob CSI PVs and no local CSI PV/PVC
consumer. Save the last successful release's values and manifest as a
baseline if the latest revision is already failed.

The installed chart was **workspace 0.13.0**, with DACS dependency
`0.1.0-pr189.71faac8`. A complete matching source chart was obtained from
[KAITO commit `a7d09a67ab1142ae0980bbc4c5992fef9f778d94`](https://github.com/kaito-project/kaito/commit/a7d09a67ab1142ae0980bbc4c5992fef9f778d94),
including `Chart.lock` and all five vendored dependency archives. Rendering
it with the deployed revision-2 values matched every parsed resource in
that revision's stored manifest. The public OCI `workspace:0.13.0` was
**not equivalent**: it lacked this installation's DACS dependency. An
incomplete chart reconstructed from Helm release JSON is not a substitute
either; that JSON can omit dependency contents. Preserve the verified
bundled dependencies instead of updating them during this change.

### 2. Use the correct GPU prerequisite override

Save this as `gpu-prereq.override.yaml`. These are the exact configuration
values applied on December 11 (preparation-only comments omitted):

```yaml
localCSIDriver:
  useLocalCSIDriver: false

dacs:
  cacheServerPrereq:
    enabled: true
    nodeSelector:
      dacs.azure.com/processing-unit: gpu
    tolerations:
      - key: sku
        operator: Equal
        value: gpu
        effect: NoSchedule
```

This is an overlay, **not a complete values file**. DACS itself was already
enabled in the existing release. In this chart, the local CSI dependency
condition is `localCSIDriver.useLocalCSIDriver`, **not**
`localCSIDriver.enabled`.

The default prerequisite selector is
`dacs.azure.com/processing-unit: cpu`. Override that **same key** as above:
adding a different selector key can leave the inherited CPU constraint in
place because Helm merges maps. If intentionally selecting by another
label, remove the inherited key with `null` and inspect the rendered
selector. A `sku=gpu:NoSchedule` toleration merely permits scheduling onto
that taint; it neither selects GPU nodes nor adds any node label.

```bash
kubectl get nodes -l 'dacs.azure.com/processing-unit=gpu'
```

A normal successful deployment requires at least one suitable matching
node. In this execution there were **zero**; the authorized configuration
was applied without broadening the selector or labeling nodes, and the
normal hook subsequently failed as described below.

### 3. Render, review, and upgrade with existing values

First render or perform a server dry run with the complete matching chart
and merged existing values. Keep all output private; it may include
Secrets or environment values. For example, after the backups above:

```bash
helm upgrade workspace '<matching-chart-path>' \
  --namespace kaito-workspace \
  --reuse-values --values ./gpu-prereq.override.yaml \
  --dry-run=server > ./private-dacs-backup/upgrade-dry-run.txt
```

Compare both the last deployed manifest and current live resources. Review
all removals, additions, image changes, controller environment changes,
and admission webhook rules before allowing the upgrade. A dry run does
not execute the disk setup or prove disk safety.

Preflight rendering exposed differences from live Workspace Deployment
environment entries and InferenceSet webhook rules. Private snapshots were
saved and restoring those specific fields was authorized if needed.
**Final verification showed both fields unchanged, with the same resource
versions; no restoration patch was required or performed.** Do not assume
that comparing two Helm renders alone captures live customizations.

The actual upgrade used the following command shape; only the private
kubeconfig/chart paths and override location are generalized here:

```bash
export KUBECONFIG='<private-kubeconfig-path>'
helm upgrade workspace '<matching-chart-path>' \
  --namespace kaito-workspace \
  --reuse-values \
  --values ./gpu-prereq.override.yaml \
  --wait --timeout 5m
```

This produced revision 4 at approximately 11:11 UTC on 2026-12-11. No
hook bypass, automatic rollback, dependency/image upgrade, or retry was
performed. Helm returned exit code 1: resource changes had applied, but
the post-upgrade prerequisite validation failed.

### 4. Verify resources, hook logs, and actual storage separately

```bash
helm status workspace --namespace kaito-workspace
helm history workspace --namespace kaito-workspace
kubectl -n kaito-workspace get daemonset csi-local-node
kubectl -n kaito-workspace get daemonset dacs-prereq -o wide
kubectl -n kaito-workspace get daemonset dacs-prereq \
  -o jsonpath='{.status.desiredNumberScheduled}/{.status.currentNumberScheduled}/{.status.numberReady}{"\n"}'
kubectl -n kaito-workspace get pods \
  -l 'app.kubernetes.io/name=dacs-prereq,app.kubernetes.io/instance=workspace' \
  -o wide
kubectl -n kaito-workspace get job dacs-prereq-rollout
kubectl -n kaito-workspace logs job/dacs-prereq-rollout
```

For this attempt, `csi-local-node` returning `NotFound` was expected.
Observed results:

| Check | Actual result |
|---|---|
| local CSI | `csi-local-node` DaemonSet and its five Pods removed; release-owned manager and other local CSI resources removed |
| Remaining registration | `CSIDriver/localdisk.csi.acstor.io` remained because it was not in the old Helm manifest; this does not mean the driver is still running |
| Prerequisite DaemonSet | Created with the exact GPU selector and toleration above |
| Matching nodes; desired/current/ready | **0 nodes; 0/0/0** |
| Prerequisite setup Pods | **None**; no NVMe initialization occurred |
| Post-upgrade hook | `dacs-prereq-rollout` failed with `BackoffLimitExceeded`; container exit code 1 |
| Helm release | Revision **4**, status **failed**, not `deployed` |
| Existing workloads | A100/H100 model Pods, CPU CacheServer, DACS manager, and Workspace controller remained Running/Ready with unchanged identities, placements, and restart counts |

The Pod `dacs-prereq-rollout-x6ndh` belonged to the **post-upgrade check
Job**, not the NVMe setup DaemonSet. Its log started with:

```text
daemon set "dacs-prereq" successfully rolled out
No nodes match the prerequisite DaemonSet
```

These lines are not contradictory. `kubectl rollout status` can succeed
for a DaemonSet with zero desired Pods. The bundled hook then checks that
the desired count is nonzero and explicitly fails otherwise. Consequently,
“successfully rolled out” alone was not a successful prerequisite setup.
The hook failure did not undo the already-applied configuration.

No node labels were changed, no CPU CacheServer was migrated, no model
configuration was modified, no disks were wiped, and no rollback was
performed. Existing PV/PVC and CRD identities were preserved. Since no
setup Pod ran, this execution makes **no claim of a verified NVMe mount**.

### 5. Follow-up to reach a usable GPU cache (not executed)

1. Identify the current intended GPU cache nodes; do not reuse disk
   assumptions about a node that has since been replaced. Check NVMe
   ownership, signatures, mounts, RAID state, and all storage consumers.
   Obtain explicit authorization for any initialization or data migration.
2. Only after that review, make the intended nodes eligible by adding
   `dacs.azure.com/processing-unit=gpu`, or deliberately correct the
   prerequisite selector in Helm values. Do not label every GPU node by
   default. The already-enabled DaemonSet may start formatting immediately
   when a node matches.
3. Inspect each actual prerequisite Pod's init-container logs, require a
   nonzero desired count with all intended nodes Ready, and independently
   verify the host NVMe/RAID mount and capacity. Resolve skipped/in-use
   disks safely rather than interpreting a successful exit as proof.
4. After the eligibility/storage issue is resolved and the upgrade is
   authorized, repeat the reviewed Helm upgrade above with the corrected
   overlay and complete matching chart. This reruns the normal
   post-upgrade hook; its `before-hook-creation` policy replaces the old
   hook Job. Verify both the hook and Helm release succeed. Deleting a
   failed Pod does not repair eligibility or Helm status; do not skip the
   hook to make the deployment appear successful.
5. **CacheServer migration is a separate change.** Configure its own
   scheduling selector and GPU toleration, and change storage to
   non-ephemeral hostPath `/var/lib/ssd/cacheserver` only on prepared nodes.
   For this chart, these settings belong under
   `cache.providers.dacs.cache.spec`: `nodeSelectorKey`,
   `nodeSelectorValue`, `tolerations`, `storage.ephemeral: false`, and
   `storage.hostPath.nodeCacheFolderPath`. Keep existing required capacity,
   scaling, and resource fields, and verify the live CRD supports the
   fields before applying. `dacs.manager.tolerations` only affects the
   controller; enabling the prerequisite alone does not move the cache or
   change its existing ephemeral storage.

Pinned source references for the reviewed prerequisite behavior:

- [DACS dependency/alias configuration](https://github.com/Azure/dacs/blob/71faac8377292e790a2291c6f9e0543d584a920c/src/subsystems/cache-controller/charts/dacs/Chart.yaml)
- [Prerequisite defaults](https://github.com/Azure/dacs/blob/71faac8377292e790a2291c6f9e0543d584a920c/helm/dacs-prereq/values.yaml)
- [DaemonSet selector and tolerations](https://github.com/Azure/dacs/blob/71faac8377292e790a2291c6f9e0543d584a920c/helm/dacs-prereq/templates/daemonset.yaml)
- [NVMe setup script](https://github.com/Azure/dacs/blob/71faac8377292e790a2291c6f9e0543d584a920c/helm/dacs-prereq/scripts/setup-raid.sh)
- [Rollout validation script](https://github.com/Azure/dacs/blob/71faac8377292e790a2291c6f9e0543d584a920c/helm/dacs-prereq/scripts/rollout-check.sh)

## KAITO-specific GPU selector recommendation and revision 6 outcome (2026-12-11)

### Observed revision 6 result: deployed with `accelerator=nvidia`

The subsequent authorized deployment completed at 11:49 UTC using the same
verified workspace 0.13.0 chart and bundled dependencies described above:

- Helm revision **6** is **deployed**. The live `dacs-prereq` node selector
  is exactly `accelerator: nvidia`; `dacs.azure.com/processing-unit` is
  absent. local CSI remains disabled.
- Both intended GPU nodes (A100 and H100) have prerequisite Pods Ready:
  desired/current/updated/ready/available are **2/2**. Init containers
  exited successfully with zero restarts.
- The normal post-upgrade rollout hook **Succeeded** at 11:48:54 UTC.
  Helm hook metadata records success; the chart's `hook-succeeded` policy
  then automatically deleted the hook Job/Pod. Absence alone is not proof
  of success. No hook was bypassed and no rollback was performed.
- After read-only disk/dependency checks and explicit initialization
  authorization, each node's previously unused NVMe was formatted as
  **ext4**, labeled `dacs`, and mounted at **`/var/lib/ssd/cacheserver`**.
  Independent host mount/device checks confirmed NVMe, not an OS-disk
  directory. No wipe, teardown, or RAID creation was performed.
- Both model Pods and the CPU CacheServer remained Ready with unchanged
  Pod identities/specifications/placements and zero restarts. Workspace
  environment entries and InferenceSet webhook rules were unchanged.
  **The CPU CacheServer was not migrated**; GPU NVMe preparation alone
  does not change CacheServer scheduling or storage.

Revision 5 had first failed because Helm used the last successful revision
2 as its update base, leaving the failed revision 4's old live GPU selector
key in place despite a corrected rendered manifest. No disk initialization
occurred during that failed attempt. A separately authorized, guarded
selector-only correction removed the stale live key, after which the
reviewed normal upgrade completed as revision 6. This is a historical
recovery record, not a recommendation to patch live resources blindly.

### Recommended KAITO-specific values: not applied

At the 11:52 UTC read-only check, both GPU nodes already carried
`kaito.sh/machine-type=gpu` and `accelerator=nvidia`; the three CPU nodes
carried neither label. **No node labels were added or changed.** For a
KAITO-specific prerequisite policy, the recommended overlay is:

```yaml
localCSIDriver:
  useLocalCSIDriver: false

dacs:
  cacheServerPrereq:
    enabled: true
    nodeSelector:
      dacs.azure.com/processing-unit: null
      accelerator: null
      kaito.sh/machine-type: gpu
    tolerations:
      - key: sku
        operator: Equal
        value: gpu
        effect: NoSchedule
```

This is a **new recommendation, not an applied or server-validated
configuration**. Revision 6 still uses `accelerator=nvidia`. It remains an
overlay on the existing DACS-enabled release, not a complete values file;
disabling local CSI still affects the entire release.

The two explicit `null` values request removal of the historical
`dacs.azure.com/processing-unit` selector (whether `gpu` in earlier user
values or `cpu` from chart defaults) and revision 6's `accelerator`
selector. Helm merges maps, and Kubernetes combines selector entries with
**AND**: merely adding the KAITO key can retain unwanted constraints.
The final expected `spec.template.spec.nodeSelector` on `DaemonSet/dacs-prereq`
is **only**:

```yaml
nodeSelector:
  kaito.sh/machine-type: gpu
```

The `sku=gpu:NoSchedule` toleration permits scheduling onto that taint; it
does not select nodes, add labels, or guarantee that other taints are
covered. The KAITO GPU label also does **not** guarantee that NVMe exists,
is unused, or has enough capacity. This selector applies to **all matching
GPU nodes**, including future additions. An enabled prerequisite DaemonSet
can automatically start disk setup, including potential formatting, when
any new matching GPU node appears. Review disk ownership, signatures,
mounts, RAID state, and storage consumers and authorize initialization
before making a node eligible. If only a subset of GPUs should participate,
use a separately reviewed explicit opt-in label/policy rather than this
all-matching-GPU selector.

### Required rendering safeguards before a future upgrade

**The YAML overlay alone is not sufficient on the observed Helm/chart
combination.** With Helm 3.16.4, local `helm template` removed a nested
selector set to `null`, but the server upgrade dry run merged nested
dependency defaults again and reintroduced
`dacs.azure.com/processing-unit: cpu`. Revision 6 therefore used a strict,
selector-only post-renderer with `--reuse-values`.

That existing post-renderer explicitly expects `accelerator: nvidia`
(with or without the reintroduced CPU default), removes only the old
`dacs.azure.com/processing-unit: cpu` line, and preserves every other
manifest byte. **Do not reuse it unchanged for the KAITO selector**: its
assertions reject the new intended selector. No replacement post-renderer
has been applied or validated as part of this documentation update.

Before a separately authorized deployment:

1. Recheck the intended matching nodes and disk safety, and privately back
   up current Helm values/manifests, live resources, and relevant workload
   state. Use the complete matching chart and existing values; do not
   change dependencies or images as part of this selector change.
2. Update and revalidate the post-renderer's strict input/output assertions
   for `kaito.sh/machine-type: gpu`. Recheck its narrowly scoped logic that
   removes only the reintroduced old default key from `dacs-prereq`.
   Require the final selector map to equal the single-key map above;
   reject unexpected selectors, retained `accelerator` entries, ambiguous
   edits, or changes outside the intended selector. Do not silently strip
   arbitrary keys to force a successful render.
3. Run a private **server upgrade dry run** with existing values,
   `--reuse-values`, the proposed overlay, and the reviewed post-renderer.
   Check the exact final selector and compare both rendered and live
   resources, including failed-release drift. Require **no extra diff**
   beyond the intended prerequisite selector change; verify other values,
   Cache settings, controller environment, and webhook rules are preserved.
   A local template alone is insufficient, and a dry run proves neither
   disk safety nor successful initialization.
4. Review the results and obtain explicit upgrade/initialization
   authorization before applying anything. Keep the normal rollout hook;
   afterward verify Helm status, hook success, nonzero prerequisite count,
   actual host NVMe mounts/capacity, and existing workload health. Treat
   any CacheServer migration as a separate authorized change.

This publication changes documentation only: it does not apply the new
selector, modify the shared override or post-renderer, label nodes, or
perform any cluster write.

## CacheServer migrated to GPU NVMe: revision 7 (2026-12-11)

### Applied result and scope

The separately authorized CacheServer migration completed at **15:09 UTC**.
This supersedes the earlier CPU-cache placement, not the historical revision
4/6 records above. Release `workspace` in `kaito-workspace` is **revision 7,
`deployed`**; the normal `dacs-prereq-rollout` hook **Succeeded** at 15:09:03
UTC. No hook was skipped and no rollback was performed.

- `Cache/cache-sample` now selects **`kaito.sh/machine-type=gpu`**, tolerates
  **`sku=gpu:NoSchedule`**, and uses non-ephemeral **hostPath
  `/var/lib/ssd/cacheserver`** instead of CPU-node `emptyDir` on the OS disk.
- **`serverSizeInGB: 100` means 100 GiB**, despite the field name: the
  controller multiplies by `1024 * 1024 * 1024`. Both the running environment
  and startup command confirm **107,374,182,400 bytes**, replacing 4 GiB.
  This provides space for the previously measured approximately 56.87 GiB
  model with headroom; it is a server limit, not a disk reservation or proof
  that a model has been cached.
- Static scaling stays **one CacheServer**, not one per GPU. CPU request/limit
  remain **250m / 1**, memory request/limit **100Mi / 2Gi**, and server threads
  **8**. Images and the other Cache settings were preserved.
- `cache-sample-0` is Running/Ready on the current **A100 GPU node**, colocated
  with the existing Qwen model. The StatefulSet UID stayed unchanged: its
  normal rolling update replaced the cache Pod; no manual StatefulSet,
  Cache CR, PV, or PVC deletion was necessary.
- Container `findmnt` reports **`/dev/nvme0n1[/ssd0]`, ext4**, mounted at
  `/var/lib/ssd/cacheserver`. Filesystem size is **943,971,160,064 bytes**;
  available space immediately after startup was **895,944,269,824 bytes**.
  This is verified NVMe, not merely a directory named `ssd` on the OS disk.
- The chart mounts hostPath using `subPath: ssd0`. Therefore the server's
  container cache root `/var/lib/ssd/cacheserver/cache-sample/cache` maps to
  host **`/var/lib/ssd/cacheserver/ssd0/cache-sample/cache`** on that device.
- Both the cache service and discovery service endpoints target the new
  Ready cache Pod. Discovery still advertises a count of **1**. Cache status
  reports `ReplicasReady`, `PodsScheduled`, and `Ready` as True.
- The existing Qwen model Pod retained its **UID, entire spec, GPU placement,
  Ready state, and zero restarts**. No model restart, inference, benchmark,
  prewarm, or model-payload download was initiated.

**Prerequisite selector is a separate setting.** It remains exactly
`accelerator=nvidia`, local CSI remains disabled, and its live Ready count
at this migration was **1/1**. The earlier **two-GPU** observation belongs
to revision 6's earlier verification; the refreshed inventory had only
**one matching GPU node**, a replacement A100. No node or cloud resource was
created by this migration. The recommended KAITO-specific **prerequisite**
selector above is **still unapplied**; only the **Cache CR's** KAITO selector
was applied here. No GPU disk was reinitialized, formatted, or wiped.

### 1. Back up and verify before changing the release

Use private files with restricted permissions; never publish raw values,
manifests, environment snapshots, or cluster credentials. Commands below
use local placeholders for the already authenticated cluster and the
**complete matching workspace chart, including bundled dependencies**.
Do not substitute a same-version public chart whose content differs.

```bash
umask 077
NS=kaito-workspace
RELEASE=workspace
PRIVATE=/path/to/private-migration-backup
CHART=/path/to/verified-full-chart/workspace
POST_RENDERER="$PRIVATE/selector-post-renderer.py"
mkdir -p "$PRIVATE"
chmod 700 "$PRIVATE"

helm history "$RELEASE" -n "$NS" -o json > "$PRIVATE/history.json"
helm get values "$RELEASE" -n "$NS" -o json > "$PRIVATE/values.json"
helm get values "$RELEASE" -n "$NS" --all -o json > "$PRIVATE/all-values.json"
helm get manifest "$RELEASE" -n "$NS" > "$PRIVATE/manifest.yaml"
helm get hooks "$RELEASE" -n "$NS" > "$PRIVATE/hooks.yaml"
kubectl get caches -A -o json > "$PRIVATE/caches.json"
kubectl get crd caches.storage.azure.com -o json > "$PRIVATE/cache-crd.json"
kubectl get nodes -o json > "$PRIVATE/nodes.json"
kubectl get pods,sts,ds,deploy,svc,endpointslices -A -o json > "$PRIVATE/workloads.json"
kubectl get pv -o json > "$PRIVATE/pv.json"
kubectl get pvc -A -o json > "$PRIVATE/pvc.json"

kubectl get nodes -l kaito.sh/machine-type=gpu
kubectl -n "$NS" get ds dacs-prereq -o wide
kubectl -n "$NS" get cache cache-sample -o yaml
kubectl -n "$NS" get sts cache-sample -o yaml
```

For **every** matching GPU node, inspect the existing mount and consumers
before admitting a CacheServer there. The applied run used read-only
`exec`/`nsenter` through an already-running Blob CSI node Pod on that node;
it created no debug Pod. Select the correct node Pod and permitted
container rather than copying a stale Pod name:

```bash
BLOB_CSI_POD='<existing-blob-csi-pod-on-the-reviewed-gpu-node>'
kubectl -n kube-system exec "$BLOB_CSI_POD" -c blob -- \
  nsenter -t 1 -m -- sh -c '
    findmnt -M /var/lib/ssd/cacheserver -o SOURCE,FSTYPE,TARGET,OPTIONS
    df -B1 /var/lib/ssd/cacheserver
    lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
    du -sh /var/lib/ssd/cacheserver
    find /var/lib/ssd/cacheserver -maxdepth 3 -mindepth 1 -print
  '
```

The preflight found ext4 on `/dev/nvme0n1`, approximately 896 GB available,
and only `lost+found` beneath the mount. Reviewed Cache CRs, hostPath users,
and PV/PVC consumers showed no competing cache directory. GPU labels alone
do not prove disk safety. Stop if the path falls back to the OS disk, is
not mounted, lacks capacity, or is owned by another consumer. Existing
prerequisite automation can act on newly eligible nodes; adding GPU nodes
requires a separate disk-ownership and initialization review.

The installed Cache schema supports `storage.hostPath` and tolerations.
Controller-template review confirmed that this particular `emptyDir` to
hostPath change affects the Pod template, **not immutable StatefulSet
volumeClaimTemplates**; the existing StatefulSet had no claim templates.
Do not generalize that conclusion to PVC-backed deployments. The controller
can recreate a StatefulSet on immutable-field errors: if preflight predicts
such a change, stop and obtain explicit data-impact approval before applying.

### 2. Overlay: change only CacheServer scheduling, storage, and capacity

Save this as `cache-nvme.override.yaml` in the private directory. It is a
**merge overlay on the current complete release values**, not a replacement
for the entire Cache spec. Required scaling and resource fields are retained.

```yaml
cache:
  providers:
    dacs:
      cache:
        spec:
          nodeSelectorKey: kaito.sh/machine-type
          nodeSelectorValue: gpu
          tolerations:
            - key: sku
              operator: Equal
              value: gpu
              effect: NoSchedule
          storage:
            ephemeral: false
            hostPath:
              nodeCacheFolderPath: /var/lib/ssd/cacheserver
          serverSizeInGB: 100
```

Do **not** add the unapplied prerequisite-selector overlay from the previous
section to this migration. The previously reviewed strict post-renderer is
required on this Helm 3.16.4/chart combination to **preserve the existing
prerequisite selector**, not to modify CacheServer scheduling. It accepts
only `accelerator: nvidia`, optionally accompanied by the accidentally
reintroduced `dacs.azure.com/processing-unit: cpu`; it removes only that CPU
line from `DaemonSet/dacs-prereq`, verifies exactly one target and the exact
expected semantic change, and otherwise preserves manifest bytes. Its
assertions must fail on any unexpected selector. Reuse the reviewed local
executable for this unchanged prerequisite policy, not an unguarded global
text substitution. The earlier warning against reusing it for a **new
prerequisite KAITO selector** still applies.

```bash
helm upgrade "$RELEASE" "$CHART" -n "$NS" --reuse-values \
  -f "$PRIVATE/values.json" -f "$PRIVATE/cache-nvme.override.yaml" \
  --post-renderer "$POST_RENDERER" --dry-run=server -o json \
  > "$PRIVATE/upgrade-dryrun.json" 2> "$PRIVATE/upgrade-dryrun.stderr"
```

Review parsed manifests and hooks against the backup before applying.
The actual review found **53 resources: only `Cache/cache-sample` changed**
(selector key/value, tolerations, storage, and size); the other **52 were
unchanged**. Hook content was equivalent except a final script newline.
The old `hostPath: null` became the intended map, with `ephemeral: false`;
there was no surviving `emptyDir` in the generated cache Pod. Prerequisite,
Workspace/controller environment, webhooks, model configuration, images,
and unrelated resources were unchanged. A local template alone is not a
substitute for this server upgrade dry run.

### 3. Apply the reviewed upgrade and verify actual storage

This is a single-replica rolling update: a brief cache-service interruption
and loss of the old Pod's **ephemeral cache** are expected. This procedure
does not copy old cache data; it does not explicitly clean an old cache
directory or delete persistent data. Run only after authorizing that impact.

```bash
helm upgrade "$RELEASE" "$CHART" -n "$NS" --reuse-values \
  -f "$PRIVATE/values.json" -f "$PRIVATE/cache-nvme.override.yaml" \
  --post-renderer "$POST_RENDERER" --wait --timeout 12m -o json \
  > "$PRIVATE/upgrade.json" 2> "$PRIVATE/upgrade.stderr"

kubectl -n "$NS" rollout status sts/cache-sample --timeout=300s
helm status "$RELEASE" -n "$NS" -o json > "$PRIVATE/release-after.json"
kubectl -n "$NS" get cache cache-sample -o yaml
kubectl -n "$NS" get pod cache-sample-0 -o wide
kubectl -n "$NS" get endpointslices \
  -l kubernetes.io/service-name=cache-sample -o yaml
kubectl -n "$NS" get endpointslices \
  -l kubernetes.io/service-name=cache-sample-discovery -o yaml
kubectl -n "$NS" get cm cache-sample-discovery-config -o yaml

kubectl -n "$NS" exec cache-sample-0 -- sh -c '
  findmnt -T /var/lib/ssd/cacheserver -o SOURCE,FSTYPE,TARGET,OPTIONS
  df -B1 /var/lib/ssd/cacheserver
  printenv CACHESERVER_CACHE_SIZE_BYTES CACHESERVER_CACHE_PATH CACHESERVER_THREADPOOL_SIZE
  du -sh /var/lib/ssd/cacheserver
'
kubectl -n "$NS" logs cache-sample-0 > "$PRIVATE/cache-startup.log"
```

Check hook `last_run.phase: Succeeded` in Helm metadata; automatic hook
cleanup means absence of the Job is not evidence of success. Verify the
live release manifest against the reviewed render, endpoint target Pod
UIDs, and the model's UID/spec/Ready/restart count against the backup.
Inspect the corresponding **host** cache root with `findmnt -T` as well.
Do not print or publish full environment snapshots.

Observed sanitized checks:

```text
release: revision 7, deployed
cache: 1 desired / 1 current / Ready=True
prerequisite selector: accelerator=nvidia; Ready=1/1
container mount: /dev/nvme0n1[/ssd0] ext4 /var/lib/ssd/cacheserver
server capacity: 107374182400 bytes (100 GiB)
server startup: --sizeLimitBytes 107374182400
server listening: port 9065, threadpool 8
model: same UID/spec/node, Ready, restarts 0
```

Current startup logs confirm an **empty cache**, no prior snapshot, and the
100 GiB limit, not the former 4 GiB limit. The server logged that InfiniBand
was unavailable and continued without IB; it subsequently started the TCP
listener normally. Historical 4 GiB upload-retry/full-cache logs are not
new failures of this Pod.

### Cold-cache, topology, and rollback limits

This was a **configuration and health verification, not a performance
experiment**. No inference, model reload, benchmark, prewarm, or payload
transfer was triggered. The new cache started cold; no model-cache hit,
load-time improvement, or removal of Blob traffic has been demonstrated.
The existing model was already loaded and stayed untouched.

One cache replica on one GPU node does **not** provide a local CacheServer
on every GPU. Currently the existing model and server share the A100 node;
clients on any other GPU node would use a **cross-node peer** path if they
use this server. Even same-node access may use the network client protocol,
not direct local-file reads. Cache misses and eviction can still cause Blob
reads; capacity alone guarantees neither hit rate nor performance.
**LMCache KV caching and DACS model-weight caching remain distinct systems**;
this change only migrates the DACS weight-cache backend.

No automatic rollback was configured or attempted. A rollback cannot
restore the deleted Pod's old `emptyDir` data, and NVMe hostPath data is
node-local, not durable across node replacement. Rolling back an arbitrary
older Helm revision may also restore incompatible prerequisite selectors
or re-enable local CSI disk ownership conflicts. If recovery is needed,
review a targeted reversal of the Cache fields against **current** values,
keep the validated prerequisite/local-CSI policy, and dry-run it with the
same safeguards before a separately approved apply. Do not delete Cache
CRs/PVs/PVCs, wipe NVMe, or force-recreate storage objects as an automatic
recovery step.

## See also

- [`enable-dacs-in-kaito-workspace.md`](./enable-dacs-in-kaito-workspace.md)
  — end-to-end enablement walkthrough on the KAITO controller side,
  including the cold-vs-warm cache benchmark that these components serve.
- [`dacs-test-result.md`](./dacs-test-result.md) — concrete cold-path
  observation on `andy-aks135` showing why `ModelMirror Ready` ≠ warm cache.
- [`dacs-vs-tachyon.md`](./dacs-vs-tachyon.md) — comparison notes.
- [`setup.md`](./setup.md) — cluster/component installation notes.
