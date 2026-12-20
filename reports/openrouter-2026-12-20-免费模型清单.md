# OpenRouter 免费模型清单 2026-12-20
> 免费 17 个（2026-12-19：+1 / -0）

## 🆕 新增 (1)
### prime-intellect/intellect-4:free
- 名称：Prime Intellect: INTELLECT-4 (free)
- 介绍：INTELLECT-4 是 Prime Intellect 推出的 284B 参数（激活 13B）MoE 模型，基于 DeepSeek-V4-Flash-Base 后训练，原生以递归语言模型（RLM）方式训练，面向长时程智能体任务、长程编码与知识工作，支持多智能体编排。上下文窗口达 1048576，仅支持文本输入输出，权重以 MIT 协议开源，并配套 prime-rl、verifiers、Prime Agent 等开源栈。该版本在 OpenRouter 及 Prime Agent 中免费使用。
- 要点：284B 总参数 / 13B 激活的 MoE 架构，上下文长度 1048576；原生递归语言模型（RLM），面向长时程智能体与多智能体编排；开源权重（MIT 协议），配套 prime-rl、verifiers、Prime Agent；免费档会采集 trace，用于 Data Factory 以生成任务、校准难度并反哺 INTELLECT-4.1 训练
- 注意：元数据中 description 被截断，RLM 的具体机制细节不完整；训练数据、基准成绩等材料未提供。
- 链接：[平台页](https://openrouter.ai/prime-intellect/intellect-4:free) ｜ <https://x.com/PrimeIntellect/status/2134141374987747573> ｜ <https://www.primeintellect.ai/blog/intellect-4> ｜ <https://www.primeintellect.ai/papers/intellect-4.pdf>

## 🗑️ 移除——无变化
- 无

## 📋 无变化 (16)
| 模型 | 名称 | 上下文 | 模态 |
|---|---|---|---|
| [google/gemma-4-26b-a4b-it:free](https://openrouter.ai/google/gemma-4-26b-a4b-it:free) | Google: Gemma 4 26B A4B  (free) | 262,144 | image、text、video→text |
| [google/gemma-4-31b-it:free](https://openrouter.ai/google/gemma-4-31b-it:free) | Google: Gemma 4 31B (free) | 262,144 | image、text、video→text |
| [google/lyria-3-clip-preview](https://openrouter.ai/google/lyria-3-clip-preview) | Google: Lyria 3 Clip Preview | 1,048,576 | text、image→text、audio |
| [google/lyria-3-pro-preview](https://openrouter.ai/google/lyria-3-pro-preview) | Google: Lyria 3 Pro Preview | 1,048,576 | text、image→text、audio |
| [google/lyria-4](https://openrouter.ai/google/lyria-4) | Google: Lyria 4 | 1,048,576 | text、audio→text、audio |
| [liquid/lfm-3-1.7b:free](https://openrouter.ai/liquid/lfm-3-1.7b:free) | LiquidAI: LFM3-1.7B (free) | 262,144 | text→text |
| [nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free](https://openrouter.ai/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free) | NVIDIA: Nemotron 3 Nano Omni (free) | 256,000 | text、audio、image、video→text |
| [nvidia/nemotron-3-ultra-550b-a55b:free](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) | NVIDIA: Nemotron 3 Ultra (free) | 1,000,000 | text→text |
| [nvidia/nemotron-3.5-lightning:free](https://openrouter.ai/nvidia/nemotron-3.5-lightning:free) | NVIDIA: Nemotron 3.5 Lightning (free) | 1,000,000 | text→text |
| [nvidia/nemotron-3.5-super-vl:free](https://openrouter.ai/nvidia/nemotron-3.5-super-vl:free) | NVIDIA: Nemotron 3.5 Super VL (free) | 1,000,000 | text、image、video→text |
| [recursive/flint-v1.1:free](https://openrouter.ai/recursive/flint-v1.1:free) | Recursive: Flint 1.1 (free) | 262,144 | text→text |
| [scaledown/toolcall-fast:free](https://openrouter.ai/scaledown/toolcall-fast:free) | ScaleDown: Toolcall Fast (free) | 100,000 | text→text |
| [scaledown/toolcall:free](https://openrouter.ai/scaledown/toolcall:free) | ScaleDown: Toolcall (free) | 1,000,000 | text→text |
| [z-ai/glm-5.3:free](https://openrouter.ai/z-ai/glm-5.3:free) | Z.ai: GLM 5.3 (free) | 1,048,576 | text→text |
| [~recursive/flint-latest:free](https://openrouter.ai/~recursive/flint-latest:free) | Recursive: Flint Latest (free) | 262,144 | text→text |
| [~z-ai/glm-latest:free](https://openrouter.ai/~z-ai/glm-latest:free) | Z.ai: GLM Latest (free) | 1,048,576 | text→text |

---
快照：data/snapshots/openrouter/2026-12-20.json
