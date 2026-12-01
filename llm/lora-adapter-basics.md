# LoRA adapter 基础：模型文件、加载方式与部署

## 1. 一句话理解

**未合并的 LoRA 微调模型，通常由“一份完整基础模型权重＋一份较小的 LoRA adapter”组成。**

这里的“基础模型”不一定是一个文件：大模型权重经常拆成多个分片。如果已经把 adapter 合并到基础权重并导出，则表现为一份新的完整模型，不再需要额外加载该 adapter。

## 2. LoRA adapter 是什么？

LoRA（Low-Rank Adaptation，低秩适配）是一种参数高效微调方法。可以把 adapter 理解为：**针对某项任务训练出来的一小份模型参数增量**。

训练 LoRA 时通常会：

1. 冻结基础模型的原始权重。
2. 在选定的层上加入小型低秩矩阵，只训练这些新增参数。
3. 保存 adapter，而不是重新保存整个大模型。

推理时相当于：

```text
原始模型的计算 + LoRA 带来的调整
```

对于某个应用 LoRA 的权重矩阵，可以表示为：

```text
W_effective = W_base + scale × B × A
```

- `W_base`：基础模型中的原始权重。
- `A`、`B`：LoRA 训练得到的低秩矩阵。
- `scale`：缩放系数，标准 LoRA 常用 `alpha / rank`，具体变体可能不同。

**Adapter 不是独立完整模型，不能单独完成推理。** 分开加载时，推理框架也不必真的构造完整的 `W_effective` 矩阵，可以将基础模型输出与低秩分支输出相加。

## 3. 通常有哪些文件？

以常见的 Hugging Face Transformers／PEFT 格式为例：

```text
base-model/
├── config.json
├── tokenizer.json
├── tokenizer_config.json
├── model.safetensors.index.json
├── model-00001-of-00004.safetensors
├── model-00002-of-00004.safetensors
├── model-00003-of-00004.safetensors
└── model-00004-of-00004.safetensors

my-lora-adapter/
├── adapter_config.json
└── adapter_model.safetensors
```

| 内容 | 作用 |
|---|---|
| 基础模型权重 | 完整模型参数，可以单独推理 |
| `model.safetensors.index.json` | 记录参数与权重分片之间的对应关系 |
| `adapter_model.safetensors` | LoRA 训练得到的小矩阵，以及可能额外保存的可训练参数 |
| `adapter_config.json` | 记录基础模型标识、LoRA rank、缩放参数、目标层等配置 |
| Tokenizer 相关文件 | 定义文本与 token ID 的转换规则，需要与训练时的配置匹配 |

上述目录结构只是示例，文件名、格式和分片数量取决于框架。某些 adapter 还包含额外训练的层、embedding 或 tokenizer 文件，**不一定只有两个文件**。配置里记录了基础模型名称，也不等于 adapter 目录包含基础模型权重。

基础模型可能是几十 GB，而 adapter 可能只有几十到几百 MB；实际大小取决于基础模型、rank、作用的层、数据类型和额外保存的参数，并非固定比例。

## 4. 推理时的两种常见用法

### 4.1 基础模型与 adapter 分开加载

```text
加载基础模型
    ↓
加载 LoRA adapter
    ↓
使用“基础模型＋adapter”处理请求
```

使用 Hugging Face PEFT 的基本加载示例：

```python
from transformers import AutoModelForCausalLM
from peft import PeftModel

base = AutoModelForCausalLM.from_pretrained("path/to/base-model")
model = PeftModel.from_pretrained(base, "path/to/lora-adapter")
model.eval()
```

得到的 `model` 就是启用了该 adapter 的模型。示例中的路径需要替换为实际路径；设备、精度、tokenizer、输入编码和文本生成逻辑按实际环境配置。这是加载方式示意，不是完整服务启动脚本。

支持多 LoRA 的推理引擎可以让不同 adapter 共享一份基础模型：

```text
                    ┌── 医疗 LoRA → 医疗请求
共享基础模型权重 ────┼── 法律 LoRA → 法律请求
                    └── 客服 LoRA → 客服请求
```

**不需要为了每个 adapter 再加载一份完整基础模型。** 不过每个 adapter 仍占用一定资源；能同时使用多少个、是否支持动态加载和不同 adapter 请求混合批处理，取决于推理引擎、模型和配置。共享基础模型不等于默认把多个 adapter 的效果叠加到同一个请求上。

### 4.2 将 adapter 合并进基础模型

在支持合并的模型、权重格式与配置下，可以将 LoRA 增量加入基础权重，再导出：

```text
基础模型权重 + LoRA 增量
          ↓ 合并并导出
一份新的完整模型权重
```

例如，承接上面的 PEFT 加载示例：

```python
merged_model = model.merge_and_unload()
merged_model.save_pretrained("path/to/merged-model")
```

还需要将匹配的 tokenizer 等必要文件一并保存或提供给部署环境；`save_pretrained()` 保存模型，不会自动替你保存另一个 tokenizer 对象。量化模型和部分 adapter 变体的合并支持、内存需求与数值行为应按所用框架版本确认，不能假设任意配置都能直接合并。

合并后，部署时只加载新的完整模型，不再单独加载该 adapter。

**如果下载的是已经合并过的模型，就不应再叠加同一个 adapter，否则相当于重复应用。** 正确的加载组合是：

```text
未合并：原始基础模型 + 对应 adapter
已合并：合并后的完整模型
```

### 4.3 两种方式如何选择？

| 部署方式 | 优点 | 代价 |
|---|---|---|
| **分开加载** | 基础模型可共享，方便切换 adapter | 引擎需要支持 LoRA，有额外管理和计算开销 |
| **合并导出** | 部署方式接近普通模型，不需要运行时 LoRA 支持 | 每个独立导出的合并版本通常都要保存完整权重，不方便共享和切换 |

多个任务或多个租户共享同一基础模型时，通常优先考虑分开加载；只部署一个固定微调版本、希望采用普通模型部署流程时，可以考虑合并导出。

## 5. Adapter 必须与基础模型匹配

不是任意 adapter 都能挂到任意大模型上。通常需要匹配：

- 基础模型架构和参数规模。
- 训练时使用的基础模型 checkpoint／版本。
- 被修改层的名称和维度。
- Tokenizer、词表和 embedding 配置，尤其是训练时修改过词表的情况。
- 推理框架对目标层、rank、精度及 adapter 类型的支持。

**同样是 7B，甚至同一个系列，也不代表 adapter 可以通用。** 即使某些权重能够按形状加载，换一个基础 checkpoint 后也不保证效果正确。

实际使用时，先确认 adapter 的模型说明和配置，再获取匹配的基础模型与 tokenizer。不要仅凭模型名称相似或参数量相同判断兼容性。

## 6. 总结

- **基础模型**提供完整的模型能力，可以独立运行。
- **LoRA adapter**保存相对基础模型的参数增量，通常体积小，不能独立运行。
- **未合并部署**需要基础模型和 adapter 两部分，适合共享基础模型、按请求选择 adapter。
- **合并部署**使用一份新的完整模型，不再额外加载已合并的 adapter。
- 不管采用哪种方式，都要确保基础 checkpoint、adapter、tokenizer 与推理框架相互兼容。

## 7. KAITO LoRA 使用文档

在 KAITO 中配置、加载和使用 LoRA adapter，可参考官方文档：

- [KAITO LoRA Adapters 使用指南](https://kaito-project.github.io/kaito/docs/lora-adapters)

具体配置及支持能力请与实际部署的 KAITO 版本和推理后端对应。
