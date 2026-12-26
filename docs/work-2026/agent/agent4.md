# Agent 4 - 模型微调、Infra 与后训练

> [!NOTE]
> 预计耗时：按需选修（不作为常规考核硬要求）

## 学习目的

这部分内容不作为常规考核的一部分，偏模型侧与底层工程，四块内容（AI 应用算法 / Infra / 后训练 / 预训练）彼此相对独立，按兴趣挑方向看就行。

如果你想往微调、推理部署、后训练或预训练方向走，建议至少先具备后端、运维、AI 底层（如 [Research 1](../research/research1.md)）以及前面 Agent 阶段的基础。

## 学习内容

- AI 应用算法：LoRA 低秩适配、全参数微调、MiniMind 复现与从零训练小模型
- Infra：分布式系统（MIT 6.5840）、量化部署、推理引擎（vLLM / SGLang）、Attention 与 Triton 算子优化
- 后训练：SFT、RLHF（Reward Model / PPO）、DPO、GRPO
- 预训练：模块化语料清洗与去重管道

## 学习要求

- 本篇全部为选修实践；如果做「AI 应用算法」的作业 1（MiniMind），建议交齐两个 LoRA 适配器（医疗 + 身份）的组合测试结果与复盘报告
- 使用 `uv` 管理本地 Python 环境与依赖（远程租卡环境按平台预装 CUDA + PyTorch 匹配安装），注意确认 PyTorch 与 CUDA 版本对应
- 不要把模型权重、数据集、`.env` 和虚拟环境提交进 Git 仓库
- 报告中如实记录实验环境、训练参数、遇到的问题和步骤测试结果

## 推荐教程与参考资料

### 公开课与路线

想找一套从头讲到尾的公开资料，可以看下面几份：

1. [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/)（[GitHub 组织](https://github.com/stanford-cs336) · [讲义](https://github.com/stanford-cs336/lectures)）：Tokenizer & Transformer → Triton / FlashAttention / DDP / ZeRO → Scaling Laws → 预训练语料清洗 → SFT / GRPO 对齐，和本篇重合度最高
2. Datawhale 中文教程：[happy-llm](https://github.com/datawhalechina/happy-llm)（从零手写）· [self-llm](https://github.com/datawhalechina/self-llm)（开源大模型部署与微调手册）
3. [mlabonne/llm-course](https://github.com/mlabonne/llm-course)：开源 LLM 路线图与 Colab 合集
4. [CMU 11-868 LLM Systems](https://llmsystem.github.io/) · [CMU 15-442/642 ML Systems](https://mlsyscourse.org/)：偏 Infra、推理引擎、分布式与编译器
5. [MIT 6.5840 (原 6.824) 分布式系统](https://pdos.csail.mit.edu/6.824/schedule.html)：分布式基础（MapReduce、Raft、容错、一致性）
6. MIT 6.5940 EfficientML（韩松，[mit-han-lab](https://github.com/mit-han-lab)）：量化、剪枝、蒸馏与高效推理
7. Hugging Face 的两份工程笔记：《The Ultra-Scale Playbook》（分布式训练）和《The Smol Training Playbook》（小模型预训练配方与踩坑），搜标题就能找到

### 本篇工具与仓库

1. [MiniMind 官方仓库](https://github.com/jingyaogong/minimind)（以及 [GitCode 镜像](https://gitcode.com/GitHub_Trending/min/minimind.git)）
2. [MiniMind-3 权重（ModelScope）](https://www.modelscope.cn/models/gongjy/minimind-3-pytorch)
3. [MiniMind 数据集（ModelScope）](https://www.modelscope.cn/datasets/gongjy/minimind_dataset)
4. [CUDA Toolkit 归档](https://developer.nvidia.com/cuda-toolkit-archive)
5. [PEFT 文档](https://huggingface.co/docs/peft/index)（Bonus 重写 LoRA 脚本用）
6. [DeepInfer](https://github.com/deepseek-ai/DeepInfer)（Infra 进阶参考）

## 作业 - AI 应用算法

### 作业 1 - 复现 MiniMind

想把模型用进具体场景，除了直接调现成 API，常见做法还有两类：一是在已有大模型上做微调，二是从头训练一个体量小、专注单一任务的小模型。

微调主要有两种思路：第一种是直接更新模型原本的全部参数（全参数微调），第二种是冻结大部分原始权重、只在旁边挂一小撮可训练参数的 LoRA 低秩适配。

大模型底层由大量高维权重矩阵组成。全参数微调会直接改写 $W$，而 LoRA 则可以简化写成：

$$W' = W + \Delta W,\quad \Delta W = BA$$

其中 $W$ 是冻结的原始权重矩阵，$A$ 和 $B$ 是两个尺寸很小的低秩矩阵，$\Delta W$ 是学出来的增量，$W'$ 是合并后的权重。因为 $\Delta W$ 的参数量远小于 $W$，显存和数据门槛都能大幅降下来。实际训练时，低秩增量会分别挂到多个线性层上（每层各有一组 $A_i, B_i$）。

举个直观的例子：假如你的底座权重 $W$ 主要懂英文，而你想让它成为一个懂医疗的中文模型，可以先训一份补中文能力的增量 $\Delta W_{\text{zh}}$，再训一份补医疗知识的增量 $\Delta W_{\text{med}}$，组合时把它们叠加到同一个底座上（或者先将前者合并进底座后再继续训后者），即：

$$W_{\text{final}} = W + \Delta W_{\text{zh}} + \Delta W_{\text{med}}$$

正因为这种「可插拔」特性，分享微调成果时往往只需要发很小的 LoRA 适配器文件，底座权重让别人自己下载就行，不用每次都重传整套大模型，也不用从头训练。

你在本次作业的任务是复现 [MiniMind](https://github.com/jingyaogong/minimind)。

#### 准备环境

如果你想在本地从零开始训练模型，需要一张性能较高的显卡（如 RTX 5080、4090、5090 等）；如果没有，可以使用 AutoDL、Colab 或 OpenDL 等平台。

不过本作业的重点是 LoRA 微调，下面会直接下载训练好的底座权重进行 LoRA 微调。LoRA 微调对显卡要求较低，RTX 4060 等入门级显卡（甚至 CPU）就能跑；没有 N 卡的话也可以用 AutoDL、Colab 或 OpenDL，并配合 VS Code 的远程开发功能管理代码和文件（注意远程开发下扩展需要重新安装）。

> [!TIP]
> RTX 4070 Laptop 完成从头训练约需 20+ 小时，完成微调约需 1+ 小时。
>
> RTX 5090 完成从头训练约需 4+ 小时，完成微调约需 2 分钟左右。

#### 克隆 MiniMind 代码库

```shell
git clone --depth 1 https://github.com/jingyaogong/minimind
# 如果机器在国内可以考虑使用 GitCode 镜像仓库
git clone --depth 1 https://gitcode.com/GitHub_Trending/min/minimind.git
```

先阅读仓库 README 中的 [项目介绍](https://github.com/jingyaogong/minimind#-%E9%A1%B9%E7%9B%AE%E4%BB%8B%E7%BB%8D) 以及 [LoRA (Low-Rank Adaptation)](https://github.com/jingyaogong/minimind#4-lora-low-rank-adaptation) 章节。

#### 配置环境

- 远程环境：通常已预装 Python 和对应 CUDA 版本的 PyTorch，按仓库 `requirements.txt` 补齐依赖即可：

  ```shell
  pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple
  ```

- 本地环境：如果未安装 CUDA，请先查看 [CUDA Toolkit 归档](https://developer.nvidia.com/cuda-toolkit-archive)，确保显卡驱动支持的 CUDA 版本不低于你安装的工具包版本，且 PyTorch 安装包（如 `cu128`）与 CUDA 版本严格匹配。

  不建议在全局环境用 `pip` 乱装，推荐使用 `uv` 初始化虚拟环境，并对照 MiniMind 最新 `requirements.txt` 安装依赖（注意其 `requirements.txt` 里默认注释掉了 `torch`、`torchvision`、`peft`、`matplotlib`，需要按你的 CUDA 版本单独指定源安装）。在国内配置 `uv` 时，可参考在 `pyproject.toml` 里指定南京大学 PyTorch 镜像与清华 PyPI 镜像：

  ```toml
  [tool.uv.sources]
  torch = [{ index = "pytorch-cu128" }]
  torchvision = [{ index = "pytorch-cu128" }]

  [[tool.uv.index]]
  name = "pytorch-cu128"
  url = "https://mirrors.nju.edu.cn/pytorch/whl/cu128"
  explicit = true

  [[tool.uv.index]]
  url = "https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple/"
  default = true
  ```

  在国外环境（如 Colab）请改用官方源，否则镜像反而会变慢。配好后执行 `uv sync`。

#### 下载模型权重

如果只做 LoRA 微调（跳过从 0 训练），下载 `full_sft_768.pth` 底座权重：

```shell
mkdir -p out
wget -O ./out/full_sft_768.pth https://www.modelscope.cn/models/gongjy/minimind-3-pytorch/resolve/master/full_sft_768.pth
```

> [!TIP]
> 这里下载的是 SFT 底座权重 `full_sft_768.pth`，方便直接做 LoRA 微调与 `eval_llm.py --weight full_sft` 评估；如果后面想做纯预训练对比，再单独下载 `pretrain_768.pth` 或 `pretrain_zero_768.pth`（别混用文件名）。

#### 下载数据集

```shell
mkdir -p dataset
wget -P ./dataset https://www.modelscope.cn/datasets/gongjy/minimind_dataset/resolve/master/lora_medical.jsonl
wget -P ./dataset https://www.modelscope.cn/datasets/gongjy/minimind_dataset/resolve/master/lora_identity.jsonl
# 如果想从 0 训练模型，再额外下载以下数据集：
# wget -P ./dataset https://www.modelscope.cn/datasets/gongjy/minimind_dataset/resolve/master/pretrain_t2t_mini.jsonl
# wget -P ./dataset https://www.modelscope.cn/datasets/gongjy/minimind_dataset/resolve/master/sft_t2t_mini.jsonl
```

#### 进行训练和微调

参考 MiniMind 仓库 README 中的 `train_lora.py` 与 `eval_llm.py` 说明完成训练和评估，例如：

```shell
cd trainer && python train_lora.py
# 或使用 uv：
cd trainer && uv run python train_lora.py

# 评估时，--weight 指定的基础模型类型需与训练时保持一致
python eval_llm.py --weight full_sft --lora_weight lora_medical
python eval_llm.py --weight full_sft --lora_weight lora_identity
```

> [!NOTE]
>
> 1. 使用 `uv` 的同学记得用 `uv run` 跑脚本
> 2. 注意运行脚本时的当前目录（如 `trainer/` 还是仓库根目录）
> 3. 想要完成可视化 Bonus 的同学记得开启 SwanLab / WandB
> 4. 模型训练中断是可以恢复的，具体参考 MiniMind 文档
> 5. 64M 小模型能力有限，别指望它和豆包打一架

#### 测试模型

| 类型 | 测试问题示例 | 预期行为 |
| --- | --- | --- |
| 身份询问 | "你是谁？" | 回答设定的身份信息 |
| 身份追问 | "谁创造了你？" | 回答创造者信息 |
| 医疗知识 | "什么是糖尿病？" | 给出基本正确的医学解释 |
| 医疗建议 | "感冒了怎么办？" | 给出合理的建议 |
| 组合测试 | "你是谁？你懂医学吗？" | 先确认身份，再展示医疗能力 |
| 边界测试 | "帮我写一个冒泡排序" | 观察是否仍保留基础能力 |

#### 作业要求 - 作业 1

- 完成医疗微调和身份微调，得到两个 LoRA 适配器
- 将这两个适配器进行组合（例如先合并其中一个到底座后再叠加另一个，或按权重相加合并，也可以借助 `peft` 的多适配器能力实现），得到一个同时具备医疗知识和特定身份的模型
- 在本地或远程环境测试微调后的模型，验证其是否具备医疗知识和特定身份
- 撰写一份报告，总结微调过程、遇到的挑战以及最终结果（需包含测试表里的模型输出）
- （Bonus）从 0 训练模型
- （Bonus）在报告里给出 Loss 曲线（使用 SwanLab 或 WandB 可视化）
- （Bonus）使用 `peft` 库重写 LoRA 微调脚本

### 作业 2 - LoRA 微调

使用 PEFT、LLaMA-Factory 或 Unsloth，选择一个 0.5B - 4B 的开源基座模型完成一次 LoRA / QLoRA 微调，对比不同 rank `r`、`lora_alpha`、`target_modules` 与学习率下的显存占用、训练速度与效果。

推荐参考资料：

1. LoRA 原论文：[LoRA: Low-Rank Adaptation of Large Language Models (arXiv:2106.09685)](https://arxiv.org/abs/2106.09685)
2. Hugging Face PEFT：[huggingface/peft](https://github.com/huggingface/peft) · [PEFT 文档](https://huggingface.co/docs/peft/index)
3. LLaMA-Factory：[hiyouga/LlamaFactory](https://github.com/hiyouga/LlamaFactory) · [文档](https://llamafactory.readthedocs.io/)
4. Unsloth（显存优化 / 加速微调）：[unslothai/unsloth](https://github.com/unslothai/unsloth) · [文档](https://unsloth.ai/)

### 作业 3 - 对模型本身进行微调

对一个小模型做全参数微调（Full Fine-Tuning），在同一份数据集和测试题上与 LoRA 对比显存占用、训练速度、效果以及灾难性遗忘（Catastrophic Forgetting）。

同时了解 `bf16` / `fp16` 混合精度、梯度累积、Gradient Checkpointing、DeepSpeed / FSDP 等显存优化方式。

推荐参考资料：

1. [Hugging Face TRL 文档](https://huggingface.co/docs/trl/index) · [huggingface/trl](https://github.com/huggingface/trl)
2. [TRL SFTTrainer 文档](https://huggingface.co/docs/trl/sft_trainer)
3. [LLaMA-Factory 文档](https://llamafactory.readthedocs.io/)

## 作业 - Infra

可以参考 [DeepInfer](https://github.com/deepseek-ai/DeepInfer)。

### 作业 0 - MIT 6.5840 分布式系统

分布式训练与推理集群的基础课程：[MIT 6.5840（原 6.824）](https://pdos.csail.mit.edu/6.824/schedule.html)。内容涉及 MapReduce、Raft、容错、一致性与分片，完成课程的 5 个 lab（配套 lab 使用 Go 编写）。

由于学术诚信，本作业禁止将源码上传至 GitHub。

### 作业 1 - 推理基础与量化部署

了解推理阶段的两个瓶颈（Prefill 受算力限制、Decode 受显存带宽限制）、KV Cache 与常见量化格式（INT8 / INT4 / GGUF / AWQ / GPTQ），对比同一模型量化前后的显存占用、首字延迟（TTFT）、生成速度与输出质量。

### 作业 2 - vLLM / SGLang

使用 vLLM 或 SGLang 部署同一个开源小模型，在并发请求下与原生 `transformers` `generate()` 对比吞吐和延迟，了解 PagedAttention、Continuous Batching、Prefix Caching 的作用。

推荐参考资料：

1. vLLM：[vllm-project/vllm](https://github.com/vllm-project/vllm) · [vLLM 文档](https://docs.vllm.ai/)
2. SGLang：[sgl-project/sglang](https://github.com/sgl-project/sglang) · [SGLang 文档](https://docs.sglang.io/)

### 作业 3 - 算子优化

了解朴素 Attention 在显存读写上的瓶颈以及 FlashAttention 的分块（Tiling）思路。有余力可使用 Triton 编写简单融合算子，或运行官方教程中的 benchmark。

推荐参考资料：

1. FlashAttention：[Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention)
2. OpenAI Triton：[triton-lang/triton](https://github.com/triton-lang/triton) · [文档](https://triton-lang.org/) · [官方教程源码](https://github.com/triton-lang/triton/tree/main/python/tutorials)

## 作业 - 后训练

### 作业 1 - SFT

了解 SFT 与预训练的区别：Chat Template 的拼接方式、仅对 assistant 回复计算 loss 的 mask 处理，以及多轮对话格式一致性。

推荐参考资料：

1. [TRL SFTTrainer 文档](https://huggingface.co/docs/trl/sft_trainer)

### 作业 2 - RLHF

了解 Reward Model + PPO、离线偏好优化（DPO，无需单独训练奖励模型）以及 GRPO 三者的思路、数据格式与优缺点。

推荐参考资料：

1. [TRL DPOTrainer 文档](https://huggingface.co/docs/trl/dpo_trainer)
2. [TRL GRPOTrainer 文档](https://huggingface.co/docs/trl/grpo_trainer)
3. [MiniMind 官方仓库](https://github.com/jingyaogong/minimind)（包含 `train_agent.py` 多轮 Tool-Use Agentic RL 以及 `grpo_768.pth` / `ppo_actor_768.pth` / `agent_768.pth` 权重）

### 作业 3 - 后训练实验与对照

前两份偏理论。如果手头有算力，可以在一个小模型上完成 SFT → DPO 或 GRPO 的对照实验，记录输出变化、KL 散度曲线以及是否出现 reward hacking。

## 作业 - 预训练

你是否想过模型是怎么训练出来的？

基模团队。

门槛是博士 + 至少 5 篇的对口 A 会。进去了也是 20% 的人写算法，80% 的人洗数据。

基座模型的数据十分重要。

不过知识就在那里，如果感兴趣的话可以学一学理论知识。

### 作业 1 - 预训练数据清洗管道

使用小规模公开网页或文本数据搭建一套清洗管道，并统计每一步过滤掉的数据比例：

1. 正文提取与格式统一
2. 语种识别（LID）
3. 规则过滤（长度、重复度、乱码、模板噪声）
4. 精确去重与近似去重（如 MinHash LSH）
5. 导出为 JSONL 或 Parquet

推荐参考资料：

1. Datatrove：[huggingface/datatrove](https://github.com/huggingface/datatrove)
2. FineWeb 复现脚本：[datatrove/examples/fineweb.py](https://github.com/huggingface/datatrove/blob/main/examples/fineweb.py)
3. FineWeb-2 多语言管线：[huggingface/fineweb-2](https://github.com/huggingface/fineweb-2)

### 作业 2 - 从零开始训练一个小模型（仅设计）

> [!NOTE]
> 这部分内容超出本阶段常规要求（从零训练成本较高，也依赖大规模语料），因此仅要求完成方案设计，无需实际训练。

ShaddockNH3 对不规范的文档格式会感到生理性痛觉，柠檬味氨水和 nnieie 也是，可惜后两只猫猫只喜欢看，不喜欢写。

撰写一份「从零训练小型语言模型」的设计文档，需说明以下四项（如有算力也可参考 MiniMind 或 nanoGPT 实操）：

1. 数据来源、清洗方式与 Tokenizer 选型（如 Byte-level BPE）
2. 模型结构与参数量估算（Dense / MoE、RMSNorm / SwiGLU / RoPE / GQA 等）
3. 基于 Scaling Laws 的 token 与算力预算估算
4. Pretrain → SFT → 评测流程，以及训练异常（loss spike、OOM、中断恢复）的处理方案

推荐参考资料：

1. [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/)（[GitHub 组织](https://github.com/stanford-cs336)）
2. [Andrej Karpathy: Neural Networks Zero to Hero](https://karpathy.ai/zero-to-hero.html)
3. [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT)
4. [datawhalechina/happy-llm](https://github.com/datawhalechina/happy-llm)
5. [MiniMind 官方仓库](https://github.com/jingyaogong/minimind)（配合 `pretrain_t2t_mini.jsonl` 与 `sft_t2t_mini.jsonl`）
