# OpenRouter 免费模型清单 2026-12-16
> 免费 16 个（2026-12-15：+2 / -1）

## 🆕 新增 (2)
### google/lyria-4
- 名称：Google: Lyria 4
- 介绍：Google Lyria 4 是 Google DeepMind 最新推出的音乐生成模型，通过 Gemini API 提供，支持文本与音频输入，可生成 45 秒至 5 分钟的完整歌曲，定价为每首 0.10 美元。它定位为“工作室协作者”，具备深度音乐理解、工作室级音质输出、分轨（stem）编辑、音频参考与歌词翻译等功能，强调对创作过程的更精细控制。
- 要点：支持生成 45 秒至 5 分钟的完整歌曲，完整歌曲定价 0.10 美元/首；输入与输出均支持文本和音频，上下文长度 1048576；提供分轨编辑、音频参考、歌词翻译等创作控制能力；已集成于 Gemini API 及 Google Flow Music
- 注意：平台元数据中的描述被截断（结尾为“48...”），生成规格（如采样率）等细节无法确认；部分功能信息来自搜索结果摘要，未见完整的 Model Card 原文。
- 链接：[平台页](https://openrouter.ai/google/lyria-4) ｜ <https://deepmind.google/models/lyria/> ｜ <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/> ｜ <https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/>
### scaledown/toolcall-fast:free
- 名称：ScaleDown: Toolcall Fast (free)
- 介绍：ScaleDown: Toolcall Fast (free) 是 ScaleDown 推出的免费约束解码模型（CDM），与 ScaleDown Toolcall 同源，但将输入上限压缩至 100k tokens，以换取更低响应延迟。模型仅输出文本，并被约束在指定工具范围内，适用于工具调用场景。该模型在 OpenRouter 等平台免费使用，提示与补全 token 均不计费，最大输出可达 90k tokens。
- 要点：ScaleDown 的免费约束解码模型（CDM），与 Toolcall 同源；输入上限 100k tokens，延迟更低，最大输出 90k tokens；文本输入输出，被约束在指定工具范围内，专注工具调用；在 OpenRouter 等平台免费使用，token 不计费
- 注意：描述中「constrained to the tools you...」一句被截断，具体工具约束机制细节不明；created 字段时间戳与搜索结果中的上架日期无法直接核对。
- 链接：[平台页](https://openrouter.ai/scaledown/toolcall-fast:free) ｜ <https://openrouter.ai/scaledown/toolcall:free> ｜ <https://modelslab.com/models/scaledown/scaledown-toolcall-fast-free> ｜ <https://scaledown.ai/>

## 🗑️ 移除 (1)
- [meta/muse-ember-1.1:free](https://openrouter.ai/meta/muse-ember-1.1:free)（最后出现：2026-12-15）

## 📋 无变化 (14)
| 模型 | 名称 | 上下文 | 模态 |
|---|---|---|---|
| [google/gemma-4-26b-a4b-it:free](https://openrouter.ai/google/gemma-4-26b-a4b-it:free) | Google: Gemma 4 26B A4B  (free) | 262,144 | image、text、video→text |
| [google/gemma-4-31b-it:free](https://openrouter.ai/google/gemma-4-31b-it:free) | Google: Gemma 4 31B (free) | 262,144 | image、text、video→text |
| [google/lyria-3-clip-preview](https://openrouter.ai/google/lyria-3-clip-preview) | Google: Lyria 3 Clip Preview | 1,048,576 | text、image→text、audio |
| [google/lyria-3-pro-preview](https://openrouter.ai/google/lyria-3-pro-preview) | Google: Lyria 3 Pro Preview | 1,048,576 | text、image→text、audio |
| [liquid/lfm-3-1.7b:free](https://openrouter.ai/liquid/lfm-3-1.7b:free) | LiquidAI: LFM3-1.7B (free) | 262,144 | text→text |
| [nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free](https://openrouter.ai/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free) | NVIDIA: Nemotron 3 Nano Omni (free) | 256,000 | text、audio、image、video→text |
| [nvidia/nemotron-3-ultra-550b-a55b:free](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) | NVIDIA: Nemotron 3 Ultra (free) | 1,000,000 | text→text |
| [nvidia/nemotron-3.5-lightning:free](https://openrouter.ai/nvidia/nemotron-3.5-lightning:free) | NVIDIA: Nemotron 3.5 Lightning (free) | 1,000,000 | text→text |
| [nvidia/nemotron-3.5-super-vl:free](https://openrouter.ai/nvidia/nemotron-3.5-super-vl:free) | NVIDIA: Nemotron 3.5 Super VL (free) | 1,000,000 | text、image、video→text |
| [recursive/flint-v1.1:free](https://openrouter.ai/recursive/flint-v1.1:free) | Recursive: Flint 1.1 (free) | 262,144 | text→text |
| [scaledown/toolcall:free](https://openrouter.ai/scaledown/toolcall:free) | ScaleDown: Toolcall (free) | 1,000,000 | text→text |
| [z-ai/glm-5.3:free](https://openrouter.ai/z-ai/glm-5.3:free) | Z.ai: GLM 5.3 (free) | 1,048,576 | text→text |
| [~recursive/flint-latest:free](https://openrouter.ai/~recursive/flint-latest:free) | Recursive: Flint Latest (free) | 262,144 | text→text |
| [~z-ai/glm-latest:free](https://openrouter.ai/~z-ai/glm-latest:free) | Z.ai: GLM Latest (free) | 1,048,576 | text→text |

---
快照：data/snapshots/openrouter/2026-12-16.json
