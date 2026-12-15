---
title: "主流大模型价格·能力·性价比横评（2026-08）：DeepSeek 涨价与 GLM-5.3-Flash 入局"
date: 2026-08-17
categories: ai
---

# 主流大模型价格、能力与性价比横评

## 版本与更新记录

> **v3.5** · 2026-12-15（恢复 SVG 价格条形图，其余保持压缩版）
> **v3.4** · 2026-12-15（全篇压缩：删重复表述，数据、结论不变）
> **v3.3** · 2026-12-15（口径勘误：峰谷含法定节假日、Pro ② 月成本、第三方美元价、图表读法）
> **v3.2** · 2026-12-15（对照官方更新日志校准 1214 数据，补 10/17、11/13 节点）
> **v3.1** · 2026-12-15（V4.1-Flash-1214 发布：昇腾 950DT 联合训练 + CUA；同价）
> **v3.0** · 2026-09-15（结构重组：横评 → 价格史 → 购买 → 建议 → 选型 → 时间线）
> **v2.2** · 2026-09-15（V4.1-Flash 换代；峰谷确认工作日）· **v2.1**（09-09 Flash 降价）· **v2.0**（08-27 GLM-5.3-Flash 入局）· **初版** 2026-08-17

2026-08-13 DeepSeek 官宣调价（8/17 生效）；9/10 Flash 降价并换代 V4.1-Flash；10/17 迭代 1017 版；11/13 开放全家桶应用 API；12/14 发布 1214 版（英伟达 GPU + 昇腾 950DT 联合训练、支持电脑操作），价格不变。本文汇总历次价格、横评、购买入口与选型建议。

---

## 一、同类型模型横评

> 单位：元 / 百万 tokens，美元按 ≈7 折算。DeepSeek 为「空闲 / 高峰」区间。

| 模型 | 厂商 | 输入（命中） | 输入（未命中） | 输出 | 上下文 | 备注 |
|---|---|---|---|---|---|---|
| GLM-5.3-Flash | 智谱 | 0.21 | 1.05 | 3.5 | 1M | 无峰谷；MIT 开源可自托管 |
| DeepSeek V4.1-Flash | DeepSeek | 0.02 / 0.04 | 1.0 / 2.0 | 4.0 / 8.0 | 1M | 原生视觉；2500 并发；12/14 同价更新（英伟达 + 昇腾 950DT 联训 + CUA） |
| DeepSeek V4-Pro | DeepSeek | 0.15 / 0.30 | 4.5 / 9.0 | 13.5 / 27.0 | 1M | 旗舰推理档；无视觉；500 并发 |
| GPT-5.6 Luna | OpenAI | — | ≈1.4 | ≈8.4 | — | 7 月底刚降 80% |
| GPT-5.6 Terra | OpenAI | — | ≈14 | ≈84 | — | 旗舰档 |
| Claude Sonnet 5 | Anthropic | — | ≈14 | ≈70 | — | 8/31 后涨至 ≈21 / 105 |
| Claude Fable 5 | Anthropic | — | ≈70 | ≈350 | — | 顶级难题档 |
| Qwen3.8-Max | 阿里云 | — | 12 | 36 | — | 国产旗舰长程档 |

**价格梯队（按输出价从低到高，相对 V4.1-Flash 空闲价）：**

| 模型 | 输出价 | 相对 |
|---|---|---|
| GLM-5.3-Flash | ≈3.5 | 低约 13% |
| DeepSeek V4.1-Flash | 4.0 / 8.0 | 基准 |
| GPT-5.6 Luna | ≈8.4 | 高约 2.1 倍 |
| DeepSeek V4-Pro | 13.5 / 27.0 | 高 3.4~6.8 倍 |
| Qwen3.8-Max | 36 | 高 9 倍 |
| Claude Sonnet 5 | ≈70（将涨至 105） | 高 17.5 倍 |
| GPT-5.6 Terra | ≈84 | 高 21 倍 |
| Claude Fable 5 | ≈350 | 高 87.5 倍 |

**输入梯队（按缓存未命中价从低到高）：** DeepSeek V4.1-Flash 1.0 / 2.0 → GLM-5.3-Flash ≈1.05 → GPT-5.6 Luna ≈1.4 → DeepSeek V4-Pro 4.5 / 9.0 → Qwen3.8-Max 12 → Claude Sonnet 5 / GPT-5.6 Terra ≈14 → Claude Fable 5 ≈70。

**缓存命中梯队（DeepSeek 绝对优势区）：**

| 模型 | 命中价 | 命中 / 未命中 |
|---|---|---|
| DeepSeek V4.1-Flash | 0.02 / 0.04 | 1 / 50 |
| DeepSeek V4-Pro | 0.15 / 0.30 | 1 / 30 |
| GLM-5.3-Flash | ≈0.21 | 1 / 5 |

**能力梯队（官方 / 第三方口径）：**

| 模型 | 关键能力指标 | 口径 |
|---|---|---|
| DeepSeek V4.1-Flash | Terminal-Bench 2.1 **90.6** / DeepSWE 74.2 / GPQA Diamond 90.9 | DeepSeek 官方 9/10 |
| DeepSeek V4.1-Flash-1214 | Terminal-Bench 4.1 **61.1** / Terminal-Bench Science 0.1 46.5 / SWE-sweep 13.1 / OSWorld V2.1 83.3* / THU-ResearchMath 65.7 | 官方 12/14（*无网 82 题子集） |
| DeepSeek V4-Pro | Terminal-Bench 2.1 87.9 / DeepSWE 62.7 / HLE 42.7（带工具 60.0） | 官方 8/13 |
| GLM-5.3-Flash | AA 综合智能 57 / DeepSWE v1.1 63.4 / AutomationBench 48.8 | 智谱官方 + Artificial Analysis |
| Claude Opus 4.8 | AA 综合智能 ≈57（与 GLM-5.3-Flash 同分水平） | Artificial Analysis |
| Claude Fable 5 | 顶级难题档（V4-Pro 报道口径 ≈97%） | 媒体报道 |

<div style="margin:16px auto;">
<svg viewBox="0 0 800 490" xmlns="http://www.w3.org/2000/svg" role="img" style="width:100%;height:auto;max-width:760px;font-family:-apple-system,Segoe UI,Microsoft YaHei,sans-serif;">
<text x="160" y="20" font-size="15" font-weight="bold" fill="#222">元 / 百万 tokens（对数刻度）</text>
<line x1="160.0" y1="38" x2="160.0" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="160.0" y="34" font-size="9" fill="#999" text-anchor="middle">0.5</text>
<line x1="216.5" y1="38" x2="216.5" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="216.5" y="34" font-size="9" fill="#999" text-anchor="middle">1</text>
<line x1="306.2" y1="38" x2="306.2" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="306.2" y="34" font-size="9" fill="#999" text-anchor="middle">3</text>
<line x1="404.4" y1="38" x2="404.4" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="404.4" y="34" font-size="9" fill="#999" text-anchor="middle">10</text>
<line x1="494.0" y1="38" x2="494.0" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="494.0" y="34" font-size="9" fill="#999" text-anchor="middle">30</text>
<line x1="592.2" y1="38" x2="592.2" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="592.2" y="34" font-size="9" fill="#999" text-anchor="middle">100</text>
<line x1="681.8" y1="38" x2="681.8" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="681.8" y="34" font-size="9" fill="#999" text-anchor="middle">300</text>
<line x1="780.0" y1="38" x2="780.0" y2="460" stroke="#ddd" stroke-width="1"/>
<text x="780.0" y="34" font-size="9" fill="#999" text-anchor="middle">1000</text>
<text x="142" y="66" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">GLM-5.3 Flash</text>
<rect x="160.0" y="48" width="158.7" height="14" fill="#9467bd" rx="2" opacity="0.9"/>
<text x="324.7" y="59" font-size="10.5" fill="#333">3.5</text>
<text x="160.0" y="41" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="68" width="60.5" height="10" fill="#9467bd" rx="2" opacity="0.35"/>
<text x="226.5" y="76" font-size="9.5" fill="#666">1.05</text>
<text x="160.0" y="62" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="118" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">DeepSeek V4 Flash</text>
<rect x="160.0" y="100" width="226.5" height="14" fill="#1f77b4" rx="2" opacity="0.9"/>
<rect x="160.0" y="100" width="169.5" height="14" fill="#1f77b4" rx="2" opacity="0.45"/>
<text x="392.0" y="111" font-size="10.5" fill="#333">4~8</text>
<text x="160.0" y="93" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="120" width="113.0" height="10" fill="#1f77b4" rx="2" opacity="0.35"/>
<text x="279.0" y="128" font-size="9.5" fill="#666">1~2</text>
<text x="160.0" y="114" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="170" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">DeepSeek V4 Pro</text>
<rect x="160.0" y="152" width="325.4" height="14" fill="#1f77b4" rx="2" opacity="0.9"/>
<rect x="160.0" y="152" width="268.8" height="14" fill="#1f77b4" rx="2" opacity="0.45"/>
<text x="491.4" y="163" font-size="10.5" fill="#333">13.5~27</text>
<text x="160.0" y="145" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="172" width="235.8" height="10" fill="#1f77b4" rx="2" opacity="0.35"/>
<text x="401.8" y="180" font-size="9.5" fill="#666">4.5~9</text>
<text x="160.0" y="166" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="222" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">GPT-5.6 Luna</text>
<rect x="160.0" y="204" width="230.1" height="14" fill="#2ca02c" rx="2" opacity="0.9"/>
<text x="396.1" y="215" font-size="10.5" fill="#333">8.4</text>
<text x="160.0" y="197" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="224" width="84.0" height="10" fill="#2ca02c" rx="2" opacity="0.35"/>
<text x="250.0" y="232" font-size="9.5" fill="#666">1.4</text>
<text x="160.0" y="218" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="274" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">Qwen3.8 Max</text>
<rect x="160.0" y="256" width="348.8" height="14" fill="#ff7f0e" rx="2" opacity="0.9"/>
<text x="514.8" y="267" font-size="10.5" fill="#333">36</text>
<text x="160.0" y="249" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="276" width="259.2" height="10" fill="#ff7f0e" rx="2" opacity="0.35"/>
<text x="425.2" y="284" font-size="9.5" fill="#666">12</text>
<text x="160.0" y="270" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="326" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">Claude Sonnet 5</text>
<rect x="160.0" y="308" width="403.1" height="14" fill="#d62728" rx="2" opacity="0.9"/>
<text x="569.1" y="319" font-size="10.5" fill="#333">70</text>
<text x="160.0" y="301" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="328" width="271.8" height="10" fill="#d62728" rx="2" opacity="0.35"/>
<text x="437.8" y="336" font-size="9.5" fill="#666">14</text>
<text x="160.0" y="322" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="378" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">GPT-5.6 Terra</text>
<rect x="160.0" y="360" width="418.0" height="14" fill="#2ca02c" rx="2" opacity="0.9"/>
<text x="584.0" y="371" font-size="10.5" fill="#333">84</text>
<text x="160.0" y="353" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="380" width="271.8" height="10" fill="#2ca02c" rx="2" opacity="0.35"/>
<text x="437.8" y="388" font-size="9.5" fill="#666">14</text>
<text x="160.0" y="374" font-size="8.5" fill="#aaa">输入(未命中)</text>
<text x="142" y="430" font-size="12.5" fill="#333" text-anchor="end" font-weight="bold">Claude Fable 5</text>
<rect x="160.0" y="412" width="534.4" height="14" fill="#d62728" rx="2" opacity="0.9"/>
<text x="700.4" y="423" font-size="10.5" fill="#333">350</text>
<text x="160.0" y="405" font-size="8.5" fill="#999">输出</text>
<rect x="160.0" y="432" width="403.1" height="10" fill="#d62728" rx="2" opacity="0.35"/>
<text x="569.1" y="440" font-size="9.5" fill="#666">70</text>
<text x="160.0" y="426" font-size="8.5" fill="#aaa">输入(未命中)</text>
<rect x="160.0" y="463" width="14" height="8" fill="#1f77b4" rx="1" opacity="0.9"/>
<text x="178.0" y="470" font-size="9.5" fill="#555">输出价（深色条=空闲，浅色叠层=高峰）</text>
<rect x="350.0" y="463" width="14" height="8" fill="#1f77b4" rx="1" opacity="0.35"/>
<text x="368.0" y="470" font-size="9.5" fill="#555">输入价（缓存未命中）</text>
<rect x="540.0" y="463" width="14" height="8" fill="#9467bd" rx="1" opacity="0.9"/>
<text x="558.0" y="470" font-size="9.5" fill="#555">GLM-5.3 Flash（无峰谷）</text>
</svg>
</div>

> 📌 **怎么读这张图**：模型自上而下按输出价从低到高排列，横轴是元/百万 tokens（对数刻度 0.5–1000）。每个模型两条横柱：上方深色=输出、下方浅色=输入（缓存未命中）；DeepSeek 的条为「空闲~高峰」区间（深色段=空闲，浅色延伸=高峰），紫色条 GLM-5.3-Flash 为单一定价。一眼可见：**GLM-5.3-Flash 与 DeepSeek 输出价最低，Claude Fable 5 最高（相差约 100 倍）**。

**横向三点**：

1. **输出侧**：GLM-5.3-Flash（3.5 元）仍是地板价；V4.1-Flash 空闲（4 元）紧随其后，高峰（8 元）仍略低于 GPT-5.6 Luna（≈8.4 元）。
2. **输入侧（重缓存负载）**：DeepSeek 断层领先——命中价 0.02 元，仅为 GLM（0.21 元）的 1/10，是 Agent 多轮 / 工具循环最优解。
3. **第三方托管**（OpenRouter 上的 DeepInfra 等）：Flash 档第三方普遍更便宜（输入 $0.08~0.14 vs 官方高峰 $0.30）；Pro 档官方空闲价仍无人能敌。

---

## 二、全版本价格对照（分模型 · 按时间线追加）

> 单位：元 / 百万 tokens，「空闲 / 高峰」；① 期为单一价，— = 未开放，④ 期为 2026-09-10 起现价。

### DeepSeek V4.1-Flash（原 V4-Flash 线；9/10 换代同价，12/14 再更新同价）

最小尺寸系列；**原生多模态视觉**（Pro 不支持）；1M 上下文 / 384K 最大输出 / 2500 并发；官方基准 Terminal-Bench 2.1 **90.6**、DeepSWE **74.2**、GPQA Diamond 90.9，同价位 Agent / 终端能力最强档。模型名用 `deepseek-flash`。

| 计费项 | ① 5 月平价 | ② 6 月底–8/16 | ③ 8/17–9/9 | ④ 9/10 起 | ④ vs ③ |
|---|---|---|---|---|---|
| 输入（缓存命中） | — | 0.02 / 0.04 | 0.05 / 0.10 | **0.02 / 0.04** | -60% |
| 输入（缓存未命中） | — | 1.0 / 2.0 | 1.5 / 3.0 | **1.0 / 2.0** | -33.3% |
| 输出 | — | 2.0 / 4.0 | 4.5 / 9.0 | **4.0 / 8.0** | -11.1% |
| 月度成本（90% 命中负载*） | — | ≈7.5 | ≈14.9 | **≈11.5** | -22.3% |

**12/14 更新 — DeepSeek-V4.1-Flash-1214：** 官方称通过**英伟达 GPU 与昇腾 950DT 联合训练**迭代，网页端 / App / API 同步；**API 调用方式与价格不变，仍用 `deepseek-flash`**，权重开源（Hugging Face、魔搭，据爱范儿）。规格同 V4.1-Flash（兼容 OpenAI 与 Anthropic API；并发 2500，为 Pro 的 5 倍）。

- **能力（官方，对比 1017 版）**：Terminal-Bench 4.1 **61.1**；Terminal-Bench Science 0.1 46.5；SWE-sweep **13.1**；OSWorld V2.1 **83.3***（*官方无网 82 题子集）；THU-ResearchMath 65.7（清华 65 题研究级数学私有集）。coding agent 分数经 Claude Code 框架测得；爱范儿报道 Terminal-Bench 4.1 从 38.9 升至 61.1（仅比 GPT-6.2 Sol 低 0.4 个百分点）。
- **效率**：官方称总输出长度与前代相近，靠并行工具调用减少等待工具返回的次数与时间；爱范儿报道 DeepSWE v1.1 用 Low 推理约 14 分钟追平旧模型 Max 的 48 分钟（−70%），Terminal-Bench 4.1 同为 Max 从 88 缩至 58 分钟。
- **Computer Use（CUA）**：重点强化长程复杂任务的自主电脑操作——授权并给明确指令后，可在后台操作电脑、读取屏幕完成系列操作；可在 **DeepSeek Harness、Codex、Claude Code、OpenCode** 等框架调用，适配 **DSH CUA / Trycua / Codex CUA** 等后端（见官方「自动电脑操作」指南）。爱范儿案例：比价加购、按简历投递、跨 Blender + Photoshop 建模出海报、给 PPT 换主题加动画。
- **配置**：DSH 0.3.0-rc2 在「插件 → 内置插件配置」开启「自动电脑操作」；macOS 需辅助功能 + 屏幕录制权限，支持 macOS 14+ / Windows 11 x64（暂不支持 WSL）；Codex 配置新版模型后调用 `@computer`（爱范儿）。
- **项目构建与自我改进**：官方称少量提示与素材从零构建完整项目（含 3D 建模与视频动态场景重建）的能力持续提升，自我训练所需的算子编写、基础设施与框架设计也增强；爱范儿提到的内部评测集为 Internal-RSI-Infra-Bench、Internal-Ascend-Kernel-Bench，许愿式编程示例有 Three.js + GLSL 金属鹈鹕、机械手解魔方、纯代码天坛与广州塔。
- **昇腾生态（爱范儿报道）**：9/30 开源 TileLang / DeepGEMM / FlashMLA / DeepEP；12/1 开源生产级推理代码 DeepInfer，昇腾 950DT 承接 V4.1-Flash 线上流量（平均输入 ~9.8 万 Token：首字时延中位 277ms、输出 138 token/s）；MiniMax M4、Kimi K3.1 Pro、中国电信星辰 Xing4.1-Preview 等已适配，昇腾已支撑 40+ 头部模型原生预训练。

### DeepSeek V4-Pro（旗舰推理档）

深度推理与 Agent 旗舰；HLE 42.7（带工具 60.0）、Terminal-Bench 2.1 87.9、DeepSWE 62.7；**不支持图像理解**；并发 500。9/10 官方宣布 9/14 后继续服务、计费不变。

| 计费项 | ① 5 月平价 | ② 6 月底–8/16 | ③ 8/17–9/9 | ④ 9/10 起 | ④ vs ① |
|---|---|---|---|---|---|
| 输入（缓存命中） | 0.025 | 0.025 / 0.05 | 0.15 / 0.30 | 0.15 / 0.30 | 6 倍 |
| 输入（缓存未命中） | 3.0 | 3.0 / 6.0 | 4.5 / 9.0 | 4.5 / 9.0 | 1.5 倍 |
| 输出 | 6.0 | 6.0 / 12.0 | 13.5 / 27.0 | 13.5 / 27.0 | 2.25 倍 |
| 月度成本（90% 命中负载*） | ≈21.7 | ≈21.7 | ≈44.6 | ≈44.6 | ≈2 倍 |

### GLM-5.3-Flash（智谱 · 对比参照）

320B 总参数、每次仅激活 18B；稀疏注意力 + 线性注意力混合架构（注意力计算量降至约 1/3、KV Cache 占用降约 4.4 倍）；原生多模态、1M 上下文；**MIT 开源可自托管**（SGLang / vLLM / TokenSpeed）；匿名测试期（Ox Alpha「牛来」）真实流量全部跑在国产 AI 芯片。

| 计费项 | 价格（无峰谷） | 美元原价 |
|---|---|---|
| 输入（缓存命中） | ≈0.21 | 0.03 |
| 输入（缓存未命中） | ≈1.05 | 0.15 |
| 输出 | ≈3.5 | 0.50 |

> *月度成本口径：输入 3000 万 token、缓存命中率 90%、输出 200 万 token/月，按各期空闲价计（① 期为平价）。Flash ① 期（5 月）正式 API 尚未公测，故无该期价格。

### 口径与换算备忘

- **峰谷规则**：高峰 = 北京时间**周一至周五（不含中国法定节假日）** 9:00–12:00、14:00–18:00；其余时段（含**周末及中国法定节假日全天**）为空闲价，空闲价 = 高峰价的一半。计费时钟只有一个，全球调用方同一时刻价格状态一致。
- **涨幅口径**：刷屏的「涨 12 倍」特指 V4-Pro 缓存命中档 **高峰价 ÷ 5 月平铺价**（0.30 ÷ 0.025）；按 7 月已含峰谷的旧价最高 6 倍——两个口径都对，媒体混用了基准。反直觉规律：**缓存命中率越高，涨幅越大**（命中率 40% 约涨 1.7 倍，90% 约涨 2.1 倍）。
- **「60 倍价差」重算**：原按 V4-Pro 旧输出价 6 元对 Claude Fable 5 的约 360 元算得；8/17 新价后重算为**空闲约 27 倍、高峰约 13 倍**。性能对标结论（≈97%、DeepSWE 跃升）仍有效，价格倍数须用最新价表重算。
- **关键换算**：命中价 = 未命中价的 1/50（9/10 起恢复，8/17–9/9 曾为 1/30）；输出 = 未命中输入的 3 倍（Flash 9/10 起为 4 倍）；高峰 = 空闲 × 2；Pro 是 Flash 的 3.4（输出）～7.5 倍（命中档）；美元按官方价折算：Flash ≈**6.67**、Pro ≈**6.82** 元/美元（粗算按 ≈7 元）。

---

## 三、厂商官网 / API 购买地址

| 厂商 | 模型 | 输出价（元/百万，空闲档） | 官网 / 购买地址 |
|---|---|---|---|
| DeepSeek | V4.1-Flash / V4-Pro | 4.0 / 13.5 | [platform.deepseek.com](https://platform.deepseek.com)（API 平台） |
| 智谱 | GLM-5.3-Flash / GLM-5.3 | ≈3.5 | [open.bigmodel.cn](https://open.bigmodel.cn)（开放平台）· 国际站 [z.ai](https://z.ai) |
| OpenAI | GPT-5.6 Luna / Terra | ≈8.4 / ≈84 | [platform.openai.com](https://platform.openai.com)（API 平台） |
| Anthropic | Claude Sonnet 5 / Opus 4.8 / Fable 5 | ≈70 / — / ≈350 | [console.anthropic.com](https://console.anthropic.com)（Console） |
| 阿里云 | Qwen3.8-Max | 36 | [bailian.console.aliyun.com](https://bailian.console.aliyun.com)（百炼） |

> 开源自托管入口：GLM-5.3-Flash 权重发布于 [huggingface.co/zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)（MIT License）。

---

## 四、落地建议（按最新事实）

1. **错峰跑批**：非实时任务挪到 18:00 后；**周末及中国法定节假日全天都是空闲价**（峰窗仅工作日 7 小时），周末跑批最划算。
2. **保缓存命中率**：固定 System Prompt / 工具定义放上下文最前，命中价 0.02 元几乎免费，是抵消涨价最有效手段。
3. **能用 Flash 就不用 Pro**：Pro 是 Flash 的 3.4～7.5 倍；Flash 已**原生支持视觉**、Agent / 终端基准反超 Pro，默认档位放 Flash。
4. **多模态任务**：走 V4.1-Flash（官方 API，`deepseek-flash`）或 GLM-5.3-Flash（可自托管、开源）。
5. **迁移提示**：旧模型名 `deepseek-v4-flash` / `deepseek-v4-flash-vision-exp` 已下线但自动路由到 V4.1-Flash，建议尽快改为 `deepseek-flash`。
6. **美区团队占时区便宜，欧区上午撞高峰**：美国（东西岸）整个工作时段都落在空闲区；欧洲团队上午正好是高峰，批量任务应挪到下午或晚上。
7. **需要操作电脑的 Agent 任务**：V4.1-Flash-1214 已支持 CUA（macOS 14+ / Windows 11 x64，需授权辅助功能 + 屏幕录制）；DSH 0.3.0-rc2 开「自动电脑操作」或 Codex 用 `@computer`，价格仍按现价计。

**海外团队高峰时段速查（2026 年夏令时）：**

| 团队所在地 | 时区 | 本地高峰时段 | 9-18 工作时段撞峰 |
|---|---|---|---|
| 北京 | UTC+8 | 9:00–12:00、14:00–18:00（工作日） | 7 小时 |
| 东京/首尔 | UTC+9 | 10:00–13:00、15:00–19:00 | 6 小时 |
| 印度 | UTC+5:30 | 6:30–9:30、11:30–15:30 | 4.5 小时 |
| 柏林/巴黎 | UTC+2 (CEST) | 3:00–6:00、8:00–12:00 | 3 小时（上午） |
| 伦敦 | UTC+1 (BST) | 2:00–5:00、7:00–11:00 | 2 小时（上午） |
| 纽约 | UTC-4 (EDT) | 前日 21:00–0:00、2:00–6:00 | 0 小时 ✅ |
| 旧金山 | UTC-7 (PDT) | 前日 18:00–21:00、23:00–3:00 | 0 小时 ✅ |

> ⚠️ 冬令时注意：北半球 10 月底后欧美进入冬令时，各时区换算相差 1 小时，峰窗整体错位；上表仅适用于 2026 年夏令时。**当前（12 月，冬令时）**：柏林/巴黎 UTC+1 → 2:00–5:00、7:00–11:00（撞峰 2h）；伦敦 UTC+0 → 1:00–4:00、6:00–10:00（撞峰 1h）；纽约 UTC-5、旧金山 UTC-8 仍为 0h。

---

## 五、按任务选模型：性价比决策图

> 按 2026-09-10 价格；没有「最好的模型」，只有「最合适的选择」。

| 任务类型 | 推荐模型 | 价格参考 | 理由 |
|---|---|---|---|
| 批量/离线（夜间跑批、数据清洗） | **V4.1-Flash 空闲时段** | ≈4 元/百万输出 | 谷价 = 峰价一半，夜间 + 周末跑批立省 50% |
| 高频实时对话（客服、聊天机器人） | **V4.1-Flash** | 8 元/百万输出（峰） | 2500 并发，千 token 输出 ≈0.008 元 |
| Agent 多轮（编码助手、工具调用） | **V4.1-Flash + 高缓存命中** | 命中输入仅 0.02 元 | 固定前缀 → 命中率 60%+，输入几乎免费；Agent 基准同价位第一 |
| 视觉/多模态（看图、界面操作） | **V4.1-Flash（官方）/ GLM-5.3-Flash（自托管）** | 4 元 / ≈3.5 元 | 均原生多模态；12/14 起 Flash 支持授权后电脑操作（CUA）；GLM 支持 MIT 开源自部署 |
| 复杂推理/长文档（分析、总结、结构化） | **V4-Pro 空闲时段** | 13.5 元/百万输出 | HLE 42.7（带工具 60.0），性能 ≈ Claude Fable 5 的 97%，价格仅 1/26 |
| 高质量编码/深度研究（关键场景不差钱） | **GPT-5.6 Terra / Claude Fable 5** | 84~350 元 | 能力天花板，稳定性与生态更成熟 |

---

## 六、事件时间线（按日期）

| 日期 | 事件 |
|---|---|
| 2026-04 | DeepSeek V4 预览版发布：Pro / Flash 双线，限时 2.5 折 |
| 2026-05 | V4-Pro 限时折扣转为永久价（输入 ¥3 / 输出 ¥6） |
| 2026-06 底 | 引入峰谷定价：北京时间工作日 9:00–12:00、14:00–18:00 高峰翻倍 |
| 2026-07-31 | V4-Flash 正式版 API 公测（Agent 能力大幅增强，适配 Codex） |
| 2026-08-06 | 公告「整体上调，预计涨幅较大」 |
| 2026-08-13 | 官宣调价方案 + V4-Pro 正式版转正（思考强度 low/high/max、原生 Responses API） |
| **2026-08-17** | **新价生效**：Pro 命中档最高 6 倍、Flash 最高 2.5 倍 |
| 2026-08-21 | V4-Flash-Vision-Exp 多模态实验模型上线（多模态 Agent 接近 Opus-4.8） |
| 2026-08-26 | 智谱发布并开源 GLM-5.3-Flash（匿名模型 Ox Alpha「牛来」掉马）；输出价 3.5 元，**输出地板价易主** |
| 2026-09-09 | DeepSeek 公告 Flash 系列降价（最高降幅 60%） |
| **2026-09-10** | **Flash 新价 12:00 生效 + V4.1-Flash 换代发布**（模型名 `deepseek-flash`、原生多模态）；V4-Pro 官宣 9/14 后继续服务 |
| 2026-09-15 | 本文 v3.0 结构重组（横评排序、价格史分模型、时间线按日期） |
| 2026-09-30 | DeepSeek 向昇腾开源 AI 基础设施（TileLang / DeepGEMM / FlashMLA / DeepEP） |
| 2026-10-17 | DeepSeek-V4.1-Flash 升级 **1017 版**（Terminal-Bench 4.0 42.3 / DeepSWE v1.1 77.0 等，价格不变）；开放自研搜索 API |
| 2026-11-13 | 开放「全家桶应用 API」：联网搜索、文件输入、阅读链接、语音与安全能力；Search / Fetch / OCR / ASR / TTS 可独立调用 |
| 2026-12-01 | DeepSeek 开源生产级推理代码 DeepInfer；昇腾 950DT 承接 V4.1-Flash 线上流量 |
| **2026-12-14** | **DeepSeek-V4.1-Flash-1214 发布**：英伟达 + 昇腾 950DT 联合训练，支持 CUA 电脑操作，价格不变 |
| 2026-12-15 | 本文 v3.2 → v3.5 更新（校准 1214 数据、口径勘误、全篇压缩并保留图表） |

---

## 数据来源

- DeepSeek 官方定价页（[api-docs.deepseek.com/quick_start/pricing](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)）、更新日志（[api-docs.deepseek.com/zh-cn/updates](https://api-docs.deepseek.com/zh-cn/updates)）、官方「自动电脑操作」指南（[guides/computer_use](https://api-docs.deepseek.com/zh-cn/guides/computer_use/)）
- DeepSeek 9/9 开放平台调价公告（界面新闻 / 澎湃 / 新浪报道）；新浪财经、Reuters、Pandaily 报道；ofox.io、aireiter.com 逐档价格核对
- 智谱官方发布（[z.ai/blog/glm-5.3-flash](https://z.ai/blog/glm-5.3-flash)）；Hugging Face（[zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)）；Artificial Analysis 综合智能指数；微信公众号《GLM-5.3 Flash 来了！比 DeepSeek 更强、更便宜》
- 微信公众号「爱范儿」《实测 DeepSeek 大更新：华为昇腾联调，「大肥鱼」也能控电脑》；DeepSeek 官方更新日志 12/14 条与 [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) 权重页
