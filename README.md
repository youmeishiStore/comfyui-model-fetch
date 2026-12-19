# comfyui-model-fetch

ComfyUI（Windows / Comfy Desktop 版）**模型下载 & 缺模型诊断**技能——一份给 AI agent（豆包 / Claude / 其他）用的操作手册。

## 解决什么问题

- ComfyUI 自带下载器写死 `huggingface.co`，国内网络直连超时，模型下不动。
- 本技能让 agent 改走国内镜像（ModelScope / hf-mirror），并把模型放进 ComfyUI 共享目录。
- 顺带诊断"工作流缺什么模型"：读后端日志列出缺失文件、应放文件夹、可选替代项。

## 设计原则

- **对话式，非自主**：内置 5 个强制检查点（C1–C5），agent 每处必须停下等用户，不许端到端静默跑完。
- **真相在日志、不在界面**：后端每次校验重扫模型目录；前端面板有缓存会滞后。判断"模型在不在"以后端日志为准。
- **可用性优先于速度**：先问镜像有没有这个文件，再比当前网络速度；速度是实测参考、不是常数。
- **原子落位**：下载写 `.part` 临时文件 → 校验 → 成功才 move 进目录；失败不留残包。

## 检查点（交互契约）

| 检查点 | 时机 | 动作 |
|---|---|---|
| C1 | 首次使用 | 测两镜像连通+小文件速度 → 汇报 → 用户选默认镜像（记入记忆） |
| C2 | 诊断前 | 请用户点运行；忽略 UI 缺模型报错（agent 自动读日志）；等确认 |
| C3 | 读日志后 | 汇报缺失清单+目标文件夹+替代项；等用户选下哪些 |
| C4 | 下载前 | 声明下什么/放哪；用户放行 |
| C5 | 下载完 | 回报文件/镜像/速度/校验/落位；提醒刷新面板或重扫后再点运行 |

## 使用方式

把 `comfyui-model-fetch.md` 喂给 agent，然后说"看看我的工作流缺什么模型"或"帮我下载 XX 模型"。agent 会按检查点走。

适用 agent（国内常用）：豆包、Kimi、通义千问、文心一言、DeepSeek、智谱清言、腾讯元宝、讯飞星火、Trae、通义灵码；编码类 Claude Code / Cursor 同样适用。
本质是把 `comfyui-model-fetch.md` 喂给 agent 当操作手册。

要求：Windows + Comfy Desktop；agent 能在该机器上执行 PowerShell。

## 文件

- `comfyui-model-fetch.md`：技能本体（单文件）。**已脱敏**：路径为占位符，不含作者真实机器布局 / install id。

## 镜像

会从这两个网站拉取模型：

- **ModelScope（魔搭）**
- **hf-mirror**

（Range 支持、gated 模型处理等细节见技能文件 `comfyui-model-fetch.md`。）

## 关键词 / Keywords

ComfyUI 模型下载 · ComfyUI 缺模型诊断 · ComfyUI Windows · Comfy Desktop · ModelScope（魔搭） · hf-mirror · HuggingFace 国内镜像 · 模型下载加速 · 工作流缺模型 · missing models · agent skill / SKILL.md · 断点续传 · 原子下载 · MiniMax H3 · Qwen · Z-Image · 豆包 · Kimi · 通义 · DeepSeek · 智谱清言 · 腾讯元宝 · 讯飞星火 · Trae · 通义灵码

## License

MIT
