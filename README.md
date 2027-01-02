# Awesome AI PPT

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![CC0](https://img.shields.io/badge/license-CC0-4cc61e.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-English-blue)](README_EN.md)
[![Website](https://img.shields.io/badge/GitHub%20Pages-awesome--ai--ppt-0f9f8f)](https://ningzimu.github.io/awesome-ai-ppt/)
[![Stars](https://img.shields.io/github/stars/ningzimu/awesome-ai-ppt?style=social)](https://github.com/ningzimu/awesome-ai-ppt)

一个关于 AI PPT、PowerPoint 自动化、PPTX 编辑和幻灯片工作流工具的开源项目精选清单。

这是一个精选列表，不是“所有相关链接大全”。本仓库重点收集能帮助 agent 或开发者创建、编辑、转换或检查演示文稿的 GitHub 仓库与技术项目。

网站：https://ningzimu.github.io/awesome-ai-ppt/

## Agent / Skill 接入

本仓库提供 `awesome-ai-ppt` skill。告诉 AI 你的场景、材料和偏好，它会结合这个清单帮你个性化推荐合适的 AI PPT 工具；也可以在你需要时辅助提交问题、准备 PR，一起贡献这个项目。

你可以对 AI 说：帮我安装 awesome-ai-ppt skill：https://github.com/ningzimu/awesome-ai-ppt/tree/main/skills/awesome-ai-ppt

手动安装：

```bash
npx -y skills@latest add ningzimu/awesome-ai-ppt \
  --skill awesome-ai-ppt \
  --agent codex \
  --global
```

示例：

```text
我想把一篇技术文章做成可编辑 PPT，重视后续修改和自动化，请使用 awesome-ai-ppt skill 帮我推荐最合适的 AI PPT 项目。
请使用 awesome-ai-ppt skill，检查这个 GitHub 项目是否适合加入清单。
```

更多说明见 [Agent 接入页面](https://ningzimu.github.io/awesome-ai-ppt/agent/)。

## 目录


- [HTML 风格 PPT 方案](#html-风格-ppt-方案)
- [图片生成式 PPT 方案](#图片生成式-ppt-方案)
- [PPTX 库生成式 PPT 方案](#pptx-库生成式-ppt-方案)
- [PPTX 库与自动化基础设施](#pptx-库与自动化基础设施)
- [收录范围](#收录范围)
- [贡献](#贡献)

## HTML 风格 PPT 方案

先生成 HTML、Web slides 或页面式演示，再导出、截图或转换为 PPT 的方案。

| 仓库 | 简介 | 标签 | 可编辑性 | Skill | Star |
| --- | --- | --- | --- | --- | --- |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 用于创建动画 HTML 演示、并将 PowerPoint 转为网页幻灯片的 skill。 | HTML-first, 转换, PDF | 源码可编辑 | Skill | 35,400 |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | Claude Code 的 HTML 原生设计 skill，覆盖高保真原型、幻灯片、动画、评审体系和 MP4 导出。 | HTML-first, PDF, 视频 | 部分可编辑 | Skill | 33,138 |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 用于生成精致 HTML 幻灯片的 AI-agent skill，内置杂志风、瑞士风布局、图片提示词、社媒封面和演示运行时。 | HTML-first, 模板, 图片式 | 源码可编辑 | Skill | 31,938 |
| [tw93/Kami](https://github.com/tw93/Kami) | 带有排版规则和文档模板的 agent skill，包含幻灯片，可将 HTML 渲染为 PDF 或 PNG，并导出可编辑 PowerPoint。 | HTML-first, 模板, PDF, MCP | 部分可编辑 | Skill | 13,386 |
| [presenton/presenton](https://github.com/presenton/presenton) | 开源 AI 演示生成器和 API，支持 PPTX/PDF 导出。 | HTML-first, 应用, 后端, MCP, 模板 | 可编辑 | MCP | 12,529 |
| [lewislulu/html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | HTML PPT Studio agent skill，提供 24 套主题、31 种布局和 20+ 动画，用于制作专业网页演示。 | HTML-first, 模板 | 源码可编辑 | Skill | 9,593 |
| [1weiho/open-slide](https://github.com/1weiho/open-slide) | 为 agent 设计的 slide framework，每页可作为 React 组件，并支持由 agent 根据反馈迭代修改。 | HTML-first, 应用, PDF | 源码可编辑 | Skill | 10,607 |
| [chuspeeism/dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | 用于生成浏览器可编辑演示文稿的 Agent skill，提供多套视觉主题，并支持导出 HTML、PDF 和可编辑 PPTX。 | HTML-first, Editor, 转换, 模板 | 可编辑 | Skill | 12,185 |
| [zarazhangrui/beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates) | 面向 coding agent 的可复用 HTML 幻灯片模板库，提供模板索引以及选择和改编 deck 的操作指南。 | HTML-first, 模板, Agent | 源码可编辑 | 否 | 5,266 |
| [sligter/LandPPT](https://github.com/sligter/LandPPT) | 基于 LLM 的演示生成平台，可把文档转换为专业 PPT，并支持模板、样式和多模型选择。 | HTML-first, 应用, 图片式, PDF, 视频 | 部分可编辑 | 否 | 3,677 |
| [allweonedev/presentation-ai](https://github.com/allweonedev/presentation-ai) | 开源 Gamma 风格 AI 演示生成器，支持主题、编辑和 PowerPoint 导出。 | HTML-first, 应用, 模板 | 部分可编辑 | 否 | 3,109 |
| [carnot-tech/jinba-consulting-pptx-skill](https://github.com/carnot-tech/jinba-consulting-pptx-skill) | 咨询风格 skill，组装 16:9 HTML 幻灯片部件并检查版式规则，用 Chrome 打印 PDF，并在需要时转换为可编辑 PowerPoint。 | HTML-first, 模板, PDF, 转换 | 部分可编辑 | Skill | 1,728 |
| [feimacode/open-design-agent-kit](https://github.com/feimacode/open-design-agent-kit) | 用于生成 HTML 海报、社媒图、落地页和幻灯片的 agent 设计套件，可导出 PDF，以及图片式或可编辑 PowerPoint。 | HTML-first, MCP, PDF, 模板, 转换 | 部分可编辑 | Skill | 1,303 |
| [op7418/dsh-guizang-design](https://github.com/op7418/dsh-guizang-design) | DeepSeek Harness 插件，网页 PPT 工作流打包了 guizang-ppt-skill 的快照并输出单个 HTML 文件，同时包含同一设计系统下的图文卡片和网页排版 skill；采用 AGPL-3.0。 | HTML-first, Plugin, 模板 | 源码可编辑 | Skill | 1,337 |
| [CRui5in/paper-ppt-agent](https://github.com/CRui5in/paper-ppt-agent) | 把论文 PDF 或 TeX 规划为 SVG 幻灯片、审查后再用 python-pptx 转成可编辑 PowerPoint 的网页应用；可调用本机 Claude Code 或 Codex，内置 PPTist 编辑器，采用 AGPL-3.0。 | HTML-first, Academic, 转换, 应用, PPTX-native | 可编辑 | 否 | 1,056 |
| [zengwenliang416/ppt-agent](https://github.com/zengwenliang416/ppt-agent) | 通过 /ppt-agent:ppt 调用的 Claude 插件，输出 1280x720 Bento Grid SVG 幻灯片和 HTML 预览。没有许可证文件，README.md 只写了 MIT。 | HTML-first, Plugin, 模板 | 源码可编辑 | Skill | 829 |
| [ItsssssJack/power-design](https://github.com/ItsssssJack/power-design) | Claude Code skill：按品牌体系和固定设计规则生成自包含的 HTML 幻灯片或响应式网站。 | HTML-first | 源码可编辑 | Skill | 856 |
| [sunbigfly/ppt-agent-skills](https://github.com/sunbigfly/ppt-agent-skills) | 代码驱动的演示文稿生成框架，强调像构建软件工程一样生成演示文稿。 | HTML-first, 图片式, 自动化 | 部分可编辑 | Skill | 939 |
| [stackblitz/bolt-slides](https://github.com/stackblitz/bolt-slides) | 附带 agent skill 的 React 演示框架，用于生成交互式、响应式 Web deck。 | HTML-first, React, Interactive | 源码可编辑 | Skill | 1,196 |
| [forguse/ref-to-pptx-skill](https://github.com/forguse/ref-to-pptx-skill) | Agent skill：把参考稿和内容材料排成 HTML/SVG 预览，再通过 PPT Master 6.9.0 及以上导出可编辑 PPTX；采用 MIT。 | HTML-first, PPTX-native, 转换 | 可编辑 | Skill | 1,150 |
| [minorun365/minorun-marp-skill](https://github.com/minorun365/minorun-marp-skill) | 面向日语 Marp 演讲幻灯片的 Claude Code skill，包含叙事、图形和深色主题规则，并通过 Marp CLI 导出和检查。 | HTML-first, Markdown, QA | 源码可编辑 | Skill | 441 |
| [thePlannerIvan/planners-ppt-hell](https://github.com/thePlannerIvan/planners-ppt-hell) | 面向策划的 skill，先把每页画成 SVG，在网页审阅台修改后，再用 python-pptx 把几何结构转换成原生可编辑 PowerPoint；采用 AGPL-3.0。 | HTML-first, PPTX-native, 转换, 模板 | 可编辑 | Skill | 251 |
| [cclank/lanshu-html-ppt-templates](https://github.com/cclank/lanshu-html-ppt-templates) | 用于商务、学术和交互演示的 agent skill，附 30 套单文件 HTML 模板；新增 skill 代码采用 MIT，原始模板未重新授权，GitHub 显示为 NOASSERTION。 | HTML-first, 模板 | 源码可编辑 | Skill | 233 |
| [mujingquan835/Dawang-ppt](https://github.com/mujingquan835/Dawang-ppt) | 中文演示组版 skill，把文档、表格和照片生成单文件离线可编辑 HTML 工作台，并可按需用 PptxGenJS 导出原生 PPTX；采用 AGPL-3.0。 | HTML-first, Editor, 转换, PPTX-native | 可编辑 | Skill | 195 |
| [code-on-sunday/slide-deck-generator](https://github.com/code-on-sunday/slide-deck-generator) | 用 React、Vite 和 Framer Motion 生成可交互浏览器幻灯片应用的 AI skill。 | HTML-first, React, Interactive, 模板 | 源码可编辑 | Skill | 153 |
| [Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill) | 先以 HTML 设计幻灯片、再转换为 SVG 并打包为可编辑 PPTX 的 Claude Code skill。 | HTML-first, 转换, 模板, PPTX-native | 可编辑 | Skill | 283 |
| [M1n-n9/academic-ppt-master](https://github.com/M1n-n9/academic-ppt-master) | 将论文和文档制作成 SVG 页面并导出为可编辑 PPTX 的学术演示 skill。 | HTML-first, PPTX-native, Academic, 转换, 模板 | 可编辑 | Skill | 389 |
| [Kuneosu/make-slide](https://github.com/Kuneosu/make-slide) | 用于生成独立 HTML 幻灯片 deck 的通用 AI skill。 | HTML-first, PDF, 模板 | 部分可编辑 | Skill | 149 |
| [Krocean/PPHTML-BD](https://github.com/Krocean/PPHTML-BD) | Claude Code 插件，把可交互网页嵌入 PowerPoint 放映并输出 .pptm，也可把同一页面重绘为不含宏的可编辑 .pptx；采用 MIT。 | HTML-first, Plugin, 转换 | 部分可编辑 | Skill | 227 |
| [pamelafox/presentation-skills](https://github.com/pamelafox/presentation-skills) | 面向教师和演讲者的演示 skill 集合，可创建 Reveal.js HTML 演示，并转换、审阅、提纲化和整理已有幻灯片；采用 MIT。 | HTML-first, Reveal.js, 转换, QA | 源码可编辑 | Skill | 138 |
| [gongnyang/awesome-html-scrolline-deck](https://github.com/gongnyang/awesome-html-scrolline-deck) | 用一条连续 GSAP 时间线制作滚动驱动 HTML 演示的 Claude Code skill 与引擎，含六种概念包，并可导出 MP4；采用 MIT。 | HTML-first, Animation, 视频 | 源码可编辑 | Skill | 132 |
| [romanticamaj/cinematic-deck](https://github.com/romanticamaj/cinematic-deck) | Claude Code 与 Codex 的 skill 和引擎，把大纲做成带 Three.js 实时 3D 场景的单文件离线 HTML 演示；采用 MIT。 | HTML-first, Animation, Interactive | 源码可编辑 | Skill | 125 |
| [KehanLiu/anim-slides](https://github.com/KehanLiu/anim-slides) | 面向 coding agent 的动画 skill，把静态 HTML 幻灯片或文档做成可交互的独立 SVG 图示和 HTML 演示；采用 MIT。 | HTML-first, Animation, QA | 源码可编辑 | Skill | 105 |
| [LearnPrompt/carl-3d-ppt](https://github.com/LearnPrompt/carl-3d-ppt) | 面向 Claude Code、Codex 和 Cursor 的 agent skill，用 Three.js 和可选 Blender 资产流程生成 100% 离线的单文件 3D HTML 交互演示；采用 MIT。 | HTML-first, Animation, Interactive | 源码可编辑 | Skill | 119 |
| [UniUni2000/slideblocks-skill](https://github.com/UniUni2000/slideblocks-skill) | 根据多种源材料创建和改进 Slidev 演示，并交付可独立打开的离线 HTML 的 agent skill；采用 MIT。 | HTML-first, Markdown, PDF, QA | 源码可编辑 | Skill | 98 |
| [AIPMAndy/LivePPT](https://github.com/AIPMAndy/LivePPT) | 把 Markdown 或 README 做成可翻页、可分享的单文件 HTML 演示的 Claude Code skill，支持主题切换和键盘控制；采用 MIT。 | HTML-first, Markdown, 模板 | 源码可编辑 | Skill | 83 |
| [eduardo-de-bastiani/slideshow-skill](https://github.com/eduardo-de-bastiani/slideshow-skill) | 用于生成和修改自包含离线 HTML 幻灯片的 agent skill，支持翻页笔导航和定点修改；采用 MIT。 | HTML-first, Animation | 源码可编辑 | Skill | 77 |
| [arifszn/slide-wright](https://github.com/arifszn/slide-wright) | 面向 Claude Code、Codex 和 Cursor 的演示 skill，先比较多个视觉方向，再生成单文件 HTML deck，并支持导出 PowerPoint 和 PDF；采用 MIT。 | HTML-first, Reveal.js, 转换, PDF | 部分可编辑 | Skill | 75 |
| [ZhouXing-AI/zhouxing-ppt-skill](https://github.com/ZhouXing-AI/zhouxing-ppt-skill) | 提供六套中英文主题的 agent skill，生成可编辑、可离线播放的 HTML 演示并支持下载 PDF；其中 Indigo Fabric 主题还可导出 PPTX；采用 MIT。 | HTML-first, 模板, PDF, Bilingual | 源码可编辑 | Skill | 73 |
| [kaisersong/slide-creator](https://github.com/kaisersong/slide-creator) | 为 Claude Code 和 OpenClaw 规划 brief 并生成零依赖 HTML 演示的 skill，可通过单独的 skill 导出 PPTX 或 PNG。仓库未声明许可证。 | HTML-first, 模板, 转换 | 源码可编辑 | Skill | 65 |
| [codesstar/next-slide](https://github.com/codesstar/next-slide) | 面向 Claude Code、Hermes Agent 和 OpenClaw 的 HTML 演示生成 skill，提供多风格、双语和 PPT 内容转换能力。 | HTML-first, 转换, Bilingual | 源码可编辑 | Skill | 57 |
| [marp-team/marp-cli](https://github.com/marp-team/marp-cli) | Marp 命令行工具，可将 Markdown 幻灯片转换为 HTML、PDF、图片和 PowerPoint 文件。 | HTML-first, Markdown, 转换 | 部分可编辑 | 否 | 3,986 |
| [archlizheng/frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) | 面向 Codex 和 Claude Code 的可编辑 HTML 演示 skill，支持拖拽缩放、页面排序、本地保存/导出和 PPTX 转网页。 | HTML-first, Editor, 转换, Skill | 源码可编辑 | Skill | 591 |
| [mucsbr/ppt-agent-workflow-san](https://github.com/mucsbr/ppt-agent-workflow-san) | Agent 工作流，可生成 HTML/PNG 幻灯片预览，并将 HTML slides 转换为原生可编辑 PowerPoint。 | HTML-first, 转换, 图片式, 自动化 | 可编辑 | Skill | 661 |
| [MYZY-AI/dokie-ai-ppt](https://github.com/MYZY-AI/dokie-ai-ppt) | 用于生成交互式 HTML slides 的 agent skill，可在 Dokie 中继续编辑并导出为 PDF、PPTX 或图片。 | HTML-first, Editor, 转换, Skill | 部分可编辑 | Skill | 72 |
| [LangChat/langchat-slides](https://github.com/LangChat/langchat-slides) | 基于 Vue 的 AI 幻灯片生成器，支持多页编辑，并可导出 PPT、PDF、PNG、SVG、JPG 和 WebP。 | HTML-first, 应用, Editor, 转换 | 部分可编辑 | 否 | 219 |
| [LearnPrompt/humanize-ppt](https://github.com/LearnPrompt/humanize-ppt) | 面向观众状态转移的演示规划 skill，支持协调下游渲染器、生成演讲备注并执行交付型 QA。 | HTML-first, 自动化, QA, PPTX-native | 部分可编辑 | Skill | 1,025 |
| [NomaDamas/slides-grab](https://github.com/NomaDamas/slides-grab) | 面向 agent 的 HTML 幻灯片创作工具，提供浏览器编辑、验证与设计门禁、图片式模式和实验性 PPTX 导出。 | HTML-first, Editor, QA, 转换, 图片式 | 源码可编辑 | Skill | 1,248 |
| [arcsin1/oh-my-ppt](https://github.com/arcsin1/oh-my-ppt) | 本地优先的 AI HTML 演示应用，支持文档与 PPTX 导入、可视化编辑、模板、动画和多格式导出。 | HTML-first, 应用, Editor, 转换, 视频 | 可编辑 | 否 | 2,949 |
| [gainubi/note-slides](https://github.com/gainubi/note-slides) | 将长篇材料整理为保留来源锚点的 HTML 笔记型 deck，并提供规划和交付检查的 agent skill。 | HTML-first, 转换, QA | 源码可编辑 | Skill | 247 |
| [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) | 用于生成 Reveal.js 演示的 coding-agent skill，支持浏览器文字编辑、溢出检查、截图复核和 PDF 导出。 | HTML-first, Reveal.js, Editor, QA, PDF | 源码可编辑 | Skill | 432 |
| [wengzige/html-deck-editor](https://github.com/wengzige/html-deck-editor) | HTML deck 转换与编辑工作区，支持浏览器本地处理、AI 辅助适配和面向 agent 修改的 MCP 工作流。 | HTML-first, Editor, 转换, MCP | 源码可编辑 | MCP | 178 |
| [daniel-style/magic-slide](https://github.com/daniel-style/magic-slide) | 用于生成自包含 HTML 演示的 agent skill，支持 Magic Move 转场、演讲备注、模块化源文件及可选研究与图片生成。 | HTML-first, Animation, Speaker notes, Research | 源码可编辑 | Skill | 170 |
| [sandeco/mira-animator](https://github.com/sandeco/mira-animator) | 用于生成动画 HTML deck 和演示视频的多 agent 工作流；PolyForm Noncommercial 允许内容变现，但禁止转售 Mira 或将其嵌入商业软件。 | HTML-first, Animation, 视频, Noncommercial | 源码可编辑 | Skill | 268 |
| [pipipi-pikachu/PPTist](https://github.com/pipipi-pikachu/PPTist) | 网页幻灯片编辑器，支持模板式 AIPPT、面向 AI 的数据 schema、丰富画布编辑及 PPTX 导入导出；采用 AGPL-3.0，并可另行取得商业许可。 | HTML-first, 应用, Editor, 转换, PPTX-native | 可编辑 | 否 | 9,571 |
| [TurkiHassan/nevermind-slides](https://github.com/TurkiHassan/nevermind-slides) | 把论文和复杂主题做成阿拉伯语叙事 1920x1080 HTML 演示的 agent skill，支持 Morph 动画、镜头推近和内置阿拉伯字体；LICENSE 文件为 MIT 并附第三方声明，GitHub 显示为 NOASSERTION。 | HTML-first, Animation, Academic, QA | 源码可编辑 | Skill | 59 |
| [SlideSpeak/slide-design-skill](https://github.com/SlideSpeak/slide-design-skill) | 根据 brief 推导视觉风格，并渲染带图表、表格和可选配图的 1920x1080 HTML 幻灯片的 agent skill；采用 MIT。 | HTML-first, 模板 | 源码可编辑 | Skill | 53 |
| [bisque-cloud/presenter](https://github.com/bisque-cloud/presenter) | 编写 HTML 幻灯片、在本地配音并发布可分享观看链接的 agent skill；采用 MIT。 | HTML-first, 视频 | 源码可编辑 | Skill | 45 |
| [TurkiHassan/tile-worlds-deck](https://github.com/TurkiHassan/tile-worlds-deck) | 根据 deck.json 生成单个离线交互 3D HTML 演示的 agent skill，支持阿拉伯语和英语；采用 MIT。 | HTML-first, Interactive, Bilingual | 源码可编辑 | Skill | 43 |
| [keanu77/htmlpptskill](https://github.com/keanu77/htmlpptskill) | 制作可离线播放的 reveal.js HTML 演示的 agent skill，支持截图质检、QR 校验、现场投票，以及讲义或原生 PPTX 导出；采用 MIT。 | HTML-first, Reveal.js, QA, PDF, 转换 | 源码可编辑 | Skill | 37 |

## 图片生成式 PPT 方案

以图像模型或整页图片为核心生成幻灯片，再打包为 PPTX、PDF、视频或网页演示的方案。

| 仓库 | 简介 | 标签 | 可编辑性 | Skill | Star |
| --- | --- | --- | --- | --- | --- |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) | 基于 Nano Banana Pro 的原生 AI PPT 应用，支持从想法、大纲、素材或页面描述生成演示，并导出可编辑 PPT。 | Image-first, 图片式, 应用, PDF, 视频 | 部分可编辑 | 否 | 16,301 |
| [op7418/NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | NanoBanana PPT Skills，用于自动生成高质量 PPT 图片和视频，支持智能转场和交互式播放。 | Image-first, 图片式, 视频 | 图片式 | Skill | 3,465 |
| [GordenSun/GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) | Codex skills：先生成整页图片式演示，再重建为带图片背景、框架、图标和可编辑文本的分层 PPTX；仓库没有 LICENSE 文件，README 允许在署名后商用。 | Image-first, 图片式, 转换 | 部分可编辑 | Skill | 2,433 |
| [helloianneo/ian-handdrawn-ppt](https://github.com/helloianneo/ian-handdrawn-ppt) | 用于生成中文手绘技术演示整页视觉的 Codex skill，以 PNG 图片形式输出。 | Image-first, 图片式 | 图片式 | Skill | 1,576 |
| [NyxTides/ppt-image-first](https://github.com/NyxTides/ppt-image-first) | 面向 Codex、Claude Code 和 Opencode CLI 的 image-first PPT skill。 | Image-first, 图片式 | 图片式 | Skill | 1,259 |
| [JuneYaooo/gpt-image2-ppt-skills](https://github.com/JuneYaooo/gpt-image2-ppt-skills) | 使用 gpt-image-2 仿制 PPTX 版式并替换内容的 skill，附带多套精选风格。 | Image-first, 图片式, 模板 | 图片式 | Skill | 1,579 |
| [ningzimu/codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | 使用 gpt-image-2 生成图片式 PowerPoint deck 的 Codex skill。 | Image-first, 图片式 | 图片式 | Skill | 8,769 |
| [HKUDS/Paper2Slides](https://github.com/HKUDS/Paper2Slides) | 通过 RAG、内容规划和图像生成把文档渲染为幻灯片图片与 PDF deck 的工作流。 | Image-first, 图片式, Academic, PDF | 图片式 | 否 | 3,893 |
| [Pikapika260214/rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt) | Codex skills：把粗糙的咨询材料做成 PNG 幻灯片和纯图片 PPTX，并用另一个 skill 逐页转成含原生文本、形状和裁图的 PPTX。 | Image-first, 图片式, 转换 | 部分可编辑 | Skill | 591 |
| [irenerachel/visual-style-ppt-skill](https://github.com/irenerachel/visual-style-ppt-skill) | 视觉风格 skill，逐页生成幻灯片图片并打包为仅含图片的 PPTX；仓库未声明许可证。 | Image-first, 图片式 | 图片式 | Skill | 407 |
| [Ronnie2025/codex-ppt-skill](https://github.com/Ronnie2025/codex-ppt-skill) | 与 ningzimu/codex-ppt-skill 不同仓库的 Codex skill，面向中文商业汇报生成整页图片，并可把页面拆成可编辑 PPTX 元素或 SVG。 | Image-first, 图片式, 转换 | 图片式 | Skill | 228 |
| [oil-oil/oil-slide](https://github.com/oil-oil/oil-slide) | 面向 Agent 的 skill：先生成整套设计稿图片，再对照设计稿还原为可编辑 HTML，并可按需导出原生 PPTX，同时支持 3:4 小红书图文和 DeepSeek Harness 插件。 | Image-first, 图片式, 转换 | 部分可编辑 | Skill | 362 |
| [grapeot/nbp_slides](https://github.com/grapeot/nbp_slides) | 基于叙事方法论和模板的 AI 幻灯片生成器，支持生成演示 deck。 | Image-first, 图片式, HTML-first, PPTX | 图片式 | 否 | 91 |
| [stevenjinlong/awesome-ppt-skills](https://github.com/stevenjinlong/awesome-ppt-skills) | Codex PPT skills，使用 gpt-image-2 生成图片式 PPT，并支持可编辑化交接。 | Image-first, 图片式 | 部分可编辑 | Skill | 76 |
| [snowmanzhuang/yixueAIganhuo-PPT](https://github.com/snowmanzhuang/yixueAIganhuo-PPT) | 基于 gpt-image-2 和 PaddleOCR 的医学学术 PPT 工作流，可从论文、PDF、图表、截图和整理材料生成幻灯片，并重建为可编辑 PPTX。 | Image-first, 图片式, Academic, 转换, PDF | 部分可编辑 | Skill | 204 |
| [nexu-io/codex-slides](https://github.com/nexu-io/codex-slides) | 图片原生的 Codex 幻灯片工作室，支持持久项目、研究、并行渲染、编辑和导出；内置社区预览仍受上游署名条款约束。 | Image-first, 图片式, 应用, Codex, MCP | 图片式 | MCP | 1,025 |
| [zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills) | 面向 Codex 和 Claude Code 的学术论文 skill：paper-deck 从论文或 arXiv 链接规划 deck brief 与逐页大纲，生成带期刊等风格的 16:9 幻灯片图片并导出 PPTX/PDF；另含论文方法图与 HTML 深度解读。仓库未声明许可证。 | Image-first, 图片式, Academic, PDF | 图片式 | Skill | 1,943 |
| [qybaihe/codex-ppt](https://github.com/qybaihe/codex-ppt) | 与 ningzimu/codex-ppt-skill 不同仓库的 Codex skill，默认生成 16:9 整页幻灯片图片并合成 PDF，也可按需重建为多层可编辑 PPTX；采用 MIT。 | Image-first, 图片式, PDF, 转换, QA | 部分可编辑 | Skill | 61 |

## PPTX 库生成式 PPT 方案

直接通过 PptxGenJS、python-pptx、Office XML 或 PowerPoint API 生成原生可编辑 PPTX 的方案。

| 仓库 | 简介 | 标签 | 可编辑性 | Skill | Star |
| --- | --- | --- | --- | --- | --- |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 从文档、URL 和 Markdown 生成原生可编辑 PowerPoint 的 AI 工作流。 | PPTX-native, 模板 | 可编辑 | Skill | 88,048 |
| [crazyykhllc-bit/CyberPPT](https://github.com/crazyykhllc-bit/CyberPPT) | Codex skill：用 ImageGen 蓝图锁定咨询页构图，再用 PptxGenJS 逐页重建为原生文本、形状、表格和图表，复杂视觉才按准入嵌入裁图。 | PPTX-native, 转换 | 部分可编辑 | Skill | 2,009 |
| [veasion/AiPPT](https://github.com/veasion/AiPPT) | 可通过主题、文件或网址生成 PPT 的 AI 工具，支持自定义模板、图表、动画和 3D 特效解析渲染。 | 自动化, 转换, 应用, PPTX-native | 可编辑 | 否 | 1,932 |
| [brianlee0113/hire-your-mck](https://github.com/brianlee0113/hire-your-mck) | 面向 Claude、Codex 和 Cursor 的 skill，把简报写成 JSON 故事线，再用 python-pptx 生成原生可编辑的 PowerPoint 图表与文本，并附带按页记录来源的 Excel 工作簿；采用 MIT。 | PPTX-native, 模板, QA | 可编辑 | Skill | 2,708 |
| [SmartSchoolAI/ai-to-pptx](https://github.com/SmartSchoolAI/ai-to-pptx) | 前后端开源的 AI PPTX 助手，支持生成大纲、选择模板、在线编辑并导出 PPTX。 | PPTX-native, 应用, 模板 | 可编辑 | 否 | 1,467 |
| [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | 面向学术演示的 Claude skill，强调行动标题、论证结构、图表纪律、引用规范和表达优先设计。 | PPTX-native, 模板 | 可编辑 | Skill | 1,980 |
| [sunchaokun/PPT-Design-Skill](https://github.com/sunchaokun/PPT-Design-Skill) | 面向 OpenCode、Claude Code 和 Codex 的设计 skill，用 pptx-designer 生成原生可编辑 PowerPoint，再检查渲染后的页面。 | PPTX-native, 模板 | 可编辑 | Skill | 572 |
| [zhouwei713/luobo-ppt](https://github.com/zhouwei713/luobo-ppt) | 使用 python-pptx 从零生成演示稿，或将已有 PPTX 美化为原生可编辑 PowerPoint 的 agent skill。 | PPTX-native, 模板 | 可编辑 | Skill | 579 |
| [barun-saha/slide-deck-ai](https://github.com/barun-saha/slide-deck-ai) | AI 辅助 PowerPoint 幻灯片生成。 | PPTX-native, 应用, 后端, PDF | 可编辑 | 否 | 382 |
| [addsumtech/slides_maker](https://github.com/addsumtech/slides_maker) | 将论文、代码仓库和文档生成原生可编辑 PPTX 的 agent skill，支持备注、图表和自动审核。 | PPTX-native, 模板, 自动化, QA | 可编辑 | Skill | 782 |
| [HuiMi24/chatppt](https://github.com/HuiMi24/chatppt) | 由 ChatGPT/Ollama 驱动的 PPT/slide 生成工具，支持中英文输出。 | PPTX-native, 应用, 后端 | 可编辑 | 否 | 306 |
| [acnlie/open-kimi-ppt-skill](https://github.com/acnlie/open-kimi-ppt-skill) | 非官方 Kimi Slides skill，编写可编辑 PPTD，并通过本地浏览器编辑器导出原生 PPTX；仓库限定用于学习与研究。 | PPTX-native, Editor | 可编辑 | Skill | 283 |
| [hustcer/pptx-nova](https://github.com/hustcer/pptx-nova) | 通过 xdoc 运行时创建、编辑、翻新、翻译和检查原生可编辑 PPTX 的 agent skill。 | PPTX-native, 自动化, QA | 可编辑 | Skill | 382 |
| [Rimagination/easyslides](https://github.com/Rimagination/easyslides) | 把论文 PDF 做成可编辑 PowerPoint 的学术 skill，保留原图和出处；默认路线写出原生 DrawingML 对象，也可先出整页图再重建；采用 MIT。 | PPTX-native, Academic, 模板, QA | 部分可编辑 | Skill | 267 |
| [CyberTimon/Powerpointer](https://github.com/CyberTimon/Powerpointer) | 基于 GPT、Python 和 python-pptx 的 PowerPoint 生成器。 | PPTX-native, 应用, 后端 | 可编辑 | 否 | 182 |
| [likaku/Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | 面向 AI agents 的咨询风 PowerPoint 设计系统，提供大量布局模式并基于 python-pptx 输出。 | PPTX-native, 模板, 自动化 | 可编辑 | Skill | 387 |
| [dminghao12-dotcom/bluewhite-ppt-skills](https://github.com/dminghao12-dotcom/bluewhite-ppt-skills) | 四套蓝白风格 skill，分别用于组会文献精读、学术答辩、创新项目答辩和工作汇报。PptxGenJS、python-pptx 和 Office XML 生成原生可编辑 PPTX；采用 MIT。 | PPTX-native, 模板 | 可编辑 | Skill | 326 |
| [Noi1r/powerpoint-skill](https://github.com/Noi1r/powerpoint-skill) | 面向学术幻灯片、公式和图表的 PowerPoint skill。 | PPTX-native, PDF, 自动化 | 可编辑 | Skill | 138 |
| [siril9/presentation-skill](https://github.com/siril9/presentation-skill) | 面向 coding agent 的 PPT skill 和 Codex plugin，把 outline.json 用 PptxGenJS 建成原生可编辑 PowerPoint，并执行版式与视觉自检；采用 MIT。 | PPTX-native, 模板, QA | 可编辑 | Skill | 120 |
| [li-2132/zhuzhu-ppt-skill](https://github.com/li-2132/zhuzhu-ppt-skill) | 面向 Claude Code 和 Codex 的学术组会 skill，用 python-pptx 生成白底原生 PowerPoint，支持演讲备注、论文裁图和预览检查；采用 MIT。 | PPTX-native, Academic, QA | 部分可编辑 | Skill | 144 |
| [123zhaozheng/SlideForge](https://github.com/123zhaozheng/SlideForge) | Agent skill：用图像模型分批生成图标和插图，切成透明素材后，与原生 OOXML 矢量形状和文字组合成可编辑 PPTX；采用 MIT。 | PPTX-native, 图片式 | 部分可编辑 | Skill | 101 |
| [ACTAshui/sjtu-ppt-template-skill](https://github.com/ACTAshui/sjtu-ppt-template-skill) | 生成上海交通大学风格可编辑 PowerPoint 的 Codex skill，正文、图表和示意图尽量保持为原生对象。仓库未声明许可证。 | PPTX-native, Academic, 模板, QA | 部分可编辑 | Skill | 92 |
| [hemu996/smart-ppt-designer](https://github.com/hemu996/smart-ppt-designer) | 按材料检索视觉风格、用 PptxGenJS 生成原生可编辑 PPTX，并执行排版检测和自评分的 agent skill；采用 MIT。 | PPTX-native, 模板, QA | 部分可编辑 | Skill | 81 |
| [appautomaton/presentation](https://github.com/appautomaton/presentation) | 面向 Claude Code 和 Codex 的 skill 组合，用 PptxGenJS 生成可编辑咨询风格 PowerPoint，另有把 HTML 做成 PDF 的 deck skill；采用 MIT。 | PPTX-native, 模板, PDF | 可编辑 | Skill | 77 |
| [AIPMAndy/PPTskill](https://github.com/AIPMAndy/PPTskill) | 基于 ppt-master 的 skill，把 PDF、DOCX、网页或 Markdown 做成 SVG 页面，并导出带 DrawingML 形状和文字的原生可编辑 PPTX；采用 MIT。 | PPTX-native, 模板, 转换 | 可编辑 | Skill | 65 |
| [tristan-mcinnis/pptx-from-layouts-skill](https://github.com/tristan-mcinnis/pptx-from-layouts-skill) | 使用模板 slide master layouts 从 Markdown 生成 PowerPoint deck 的 Claude Code skill。 | PPTX-native, 模板, 自动化 | 可编辑 | Skill | 45 |
| [OMSociety/dsh-ppt-maker](https://github.com/OMSociety/dsh-ppt-maker) | DeepSeek Harness 插件与 skill，从 PPTD 工程创建、改稿、质检并导出可编辑 PPTX；LICENSE 文件为 MIT-NA，GitHub 显示为 NOASSERTION。 | PPTX-native, Plugin, QA, PDF | 部分可编辑 | Skill | 40 |
| [CoraEJones/research_ppt_skill](https://github.com/CoraEJones/research_ppt_skill) | 制作科研组会 PowerPoint 的 skill，公式、图表和连接线保持为原生可编辑对象。仓库未声明许可证。 | PPTX-native, Academic, QA | 可编辑 | Skill | 37 |
| [LameGz/MemoPPT](https://github.com/LameGz/MemoPPT) | 先编写 HTML 与 SVG 幻灯片，再用 python-pptx 编译为原生可编辑 PPTX 的 Hermes skill；采用 MIT。 | PPTX-native, 模板, QA | 部分可编辑 | Skill | 33 |
| [liustack/pptwise](https://github.com/liustack/pptwise) | 在本地用 PptxGenJS 渲染原生可编辑 PPTX 的 agent skill 与 DeepSeek Harness 插件；图表柱是可编辑形状，不是原生图表对象；采用 MIT。 | PPTX-native, Plugin, 模板 | 部分可编辑 | Skill | 33 |
| [lalalalulu2/uni-slides](https://github.com/lalalalulu2/uni-slides) | 把内容填入真实高校或职场模板的 agent skill，默认输出可编辑 PPTX，也可选 Marp HTML 或 LaTeX Beamer；LICENSE 文件为 MIT 并附商标声明，GitHub 显示为 NOASSERTION。 | PPTX-native, Academic, 模板 | 可编辑 | Skill | 32 |
| [PHY041/claude-skill-academic-ppt](https://github.com/PHY041/claude-skill-academic-ppt) | 从 LaTeX 或 PDF 生成学术答辩 PPT 的 Claude Code skill，支持图表、备注和 Q&A 预测。 | PPTX-native, PDF, 模板 | 部分可编辑 | Skill | 32 |
| [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) | 用于反思式 PowerPoint 生成的 agentic framework，支持 PPTX 导出、离线模式、WebUI、CLI 和 MCP。 | PPTX-native, Agent, MCP, Research | 可编辑 | MCP | 5,359 |
| [GordenSun/GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) | 通过结构化文本编辑和内置模板生成可编辑 PowerPoint 的 python-pptx skill；其中模板仅限个人、研究和非商业教育用途。 | PPTX-native, 模板, 自动化 | 可编辑 | Skill | 4,746 |
| [YOOTeam/OpenPPT](https://github.com/YOOTeam/OpenPPT) | 开源 AI PPT 编辑器，覆盖生成、导入、在线编辑、演示播放和 Office 兼容 PPTX 导出。 | PPTX-native, 应用, Editor, 模板 | 可编辑 | 否 | 1,103 |
| [OpenDCAI/Paper2Any](https://github.com/OpenDCAI/Paper2Any) | 面向论文的多模态工作流，可生成可编辑科研图、图解、海报和幻灯片，包含 Paper2PPT、PDF2PPT 和 Image2PPT。 | PPTX-native, Academic, 转换, 图片式 | 可编辑 | 否 | 2,833 |
| [zouchenzhen/thesis-defense-pptx-skill](https://github.com/zouchenzhen/thesis-defense-pptx-skill) | 从 LaTeX 或 PDF 论文和 PPTX 模板生成可编辑论文答辩 PowerPoint 的 Claude Code skill。 | PPTX-native, Academic, 模板, PDF | 可编辑 | Skill | 296 |
| [Sven-LI-sankyuu/presentation-skills](https://github.com/Sven-LI-sankyuu/presentation-skills) | 围绕精修、可编辑、可验证 PowerPoint deck 生成工作流的演示 skill 集合。 | PPTX-native, 模板, 自动化, QA | 可编辑 | Skill | 183 |
| [jitOffice/aippt](https://github.com/jitOffice/aippt) | Vue AI 演示编辑器，支持多模型生成、Canvas 编辑，并通过 PptxGenJS 导出 PPTX。 | PPTX-native, 应用, Editor, 模板 | 可编辑 | 否 | 75 |
| [MartinPacker/md2pptx](https://github.com/MartinPacker/md2pptx) | 基于 python-pptx 的 Markdown 转 PowerPoint 工具，支持模板。 | PPTX-native, Markdown, 模板, CLI | 可编辑 | 否 | 517 |
| [bowenliang123/markdown-exporter](https://github.com/bowenliang123/markdown-exporter) | Agent skill、Dify plugin 和 CLI，可将 Markdown 导出为 PPTX、DOCX、HTML、PDF 等格式，并支持模板。 | PPTX-native, Markdown, 转换, 模板 | 可编辑 | Skill | 278 |

## PPTX 库与自动化基础设施

底层 PPTX 库、MCP、Office 自动化、后端服务，以及可编辑重建与转换基础设施。

| 仓库 | 简介 | 标签 | 可编辑性 | Skill | Star |
| --- | --- | --- | --- | --- | --- |
| [gitbrent/PptxGenJS](https://github.com/gitbrent/PptxGenJS) | 用于创建 PowerPoint 的 JavaScript 库。 | 库, PPTX-native, 自动化 | 可编辑 | 否 | 6,531 |
| [open-xml-templating/docxtemplater](https://github.com/open-xml-templating/docxtemplater) | 通过占位符、循环和条件生成 DOCX 与 PPTX 的模板引擎；高级 PowerPoint 模块为商业模块。 | 库, 模板, 自动化, PPTX-native | 可编辑 | 否 | 3,663 |
| [scanny/python-pptx](https://github.com/scanny/python-pptx) | 用于创建和更新 PowerPoint 文件的 Python 库。 | 库, PPTX-native, 自动化 | 可编辑 | 否 | 3,627 |
| [fatdog-pro/image-ppt](https://github.com/fatdog-pro/image-ppt) | 以 README.md 和 image-ppt.zip 分发的 skill，把上传的科研示意图重绘为 PowerPoint、WPS 或 Illustrator 中的原生可编辑对象。仓库根目录没有许可证文件；压缩包内含 MIT 许可证。 | 转换, 图片式, 自动化 | 可编辑 | Skill | 469 |
| [singerla/pptx-automizer](https://github.com/singerla/pptx-automizer) | 用于修改、合并和模板化 PowerPoint 文件的 Node.js 库。 | 库, 自动化, PPTX-native, 模板 | 可编辑 | 否 | 256 |
| [Arinin77/image2editable-ppt](https://github.com/Arinin77/image2editable-ppt) | 把示意图、截图和论文插图重建为带原生文字、形状和连接线的可编辑 PowerPoint 的 Codex skill。 | 转换, 图片式, PPTX-native | 可编辑 | Skill | 192 |
| [wyozi/react-pptx](https://github.com/wyozi/react-pptx) | PptxGenJS 的 React 封装，可在 Node.js 或浏览器中通过声明式 JSX 组件创建 PowerPoint。 | 库, React, PPTX-native | 可编辑 | 否 | 216 |
| [EveryInc/hands-on-deck](https://github.com/EveryInc/hands-on-deck) | 面向 agent 的 PowerPoint CLI 与 skill，支持检查、补丁编辑、创建、渲染、lint 和验证 PPTX。 | CLI, 自动化, PPTX-native, QA | 可编辑 | Skill | 228 |
| [atharva9167j/dom-to-pptx](https://github.com/atharva9167j/dom-to-pptx) | 客户端 DOM/CSS 转可编辑 PowerPoint 工具，并提供 agent skill 安装器。 | HTML-first, 转换, 库, PPTX-native | 可编辑 | Skill | 407 |
| [JuniverseCoder/MinerU2PPT](https://github.com/JuniverseCoder/MinerU2PPT) | 使用结构提取把 PDF 和图片转换为可编辑 PowerPoint。 | 转换, PPTX-native, PDF, 图片式 | 可编辑 | 否 | 198 |
| [xiao24bei/xiaobei-skill-image-to-vba](https://github.com/xiao24bei/xiaobei-skill-image-to-vba) | 将学术图像和幻灯片截图重建为可编辑 Office shapes 与 VBA 代码的 agent skill。 | 转换, 图片式, VBA, PowerPoint, 自动化 | 可编辑 | Skill | 681 |
| [frederick-kk/ppt-rebuilder-king](https://github.com/frederick-kk/ppt-rebuilder-king) | 以 ChatGPT 项目包分发，把单页截图重建为可编辑 PPTX：正文和基础图形使用原生对象，复杂艺术字和图标裁成图片；第一方代码采用 MIT。 | 转换, 图片式 | 部分可编辑 | 否 | 153 |
| [SlideSpeak/slidespeak-backend](https://github.com/SlideSpeak/slidespeak-backend) | SlideSpeak 后端，支持 AI 总结、问答和 PowerPoint 创建流程。 | 后端, 自动化, 转换, PPTX-native, PDF | 未确认 | 否 | 95 |
| [CodingFeng101/slide-alchemy](https://github.com/CodingFeng101/slide-alchemy) | 把图片式 PPTX、幻灯片截图和扫描页重建为可编辑 PowerPoint 的 Codex 与 Claude Code skill，输出原生文字、形状，以及重绘或裁切的图片；采用 MIT。 | 转换, 图片式, PPTX-native, OCR | 部分可编辑 | Skill | 80 |
| [jiang-zl/lotraAI-image2slide-skill](https://github.com/jiang-zl/lotraAI-image2slide-skill) | 把科研图重建为分层可编辑 PowerPoint 的 Codex skill，文字、形状、连接线和 Office Math 使用原生对象。仓库未声明许可证。 | 转换, 图片式, Academic | 部分可编辑 | Skill | 46 |
| [trsdn/mcp-server-ppt](https://github.com/trsdn/mcp-server-ppt) | 通过 Windows PowerPoint COM API 自动化创建、编辑和导出 PowerPoint 的 MCP server 与 CLI。 | MCP, 自动化, PowerPoint, COM | 可编辑 | MCP | 44 |
| [ningzimu/image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | 把幻灯片图片、PDF 和图片版 PPTX 转换为可编辑 PowerPoint deck 的 Codex skill。 | 转换, 图片式, PDF | 可编辑 | Skill | 3,822 |
| [PHPOffice/PHPPresentation](https://github.com/PHPOffice/PHPPresentation) | 用于创建和写入 PowerPoint 与 OpenDocument 演示文件的 LGPL-3.0 PHP 库。 | 库, PPTX-native, 自动化 | 可编辑 | 否 | 1,368 |
| [ykuwai/ppt-mcp](https://github.com/ykuwai/ppt-mcp) | 通过 COM 自动化实时控制 PowerPoint 的 MCP server。 | MCP, 自动化, PowerPoint | 可编辑 | MCP | 167 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 面向 AI agent 的本地优先 Office CLI，可在无需 Microsoft Office 的情况下创建、检查、编辑、渲染和自动化 PowerPoint。 | CLI, 自动化, PPTX-native, Preview | 可编辑 | Skill | 34,437 |
| [laihenyi/NBLM2PPTX](https://github.com/laihenyi/NBLM2PPTX) | 将 NotebookLM 导出的 PDF 幻灯片转换为带背景图和可编辑文字层的 PPTX。 | 转换, PDF, 图片式, PPTX-native | 部分可编辑 | 否 | 356 |
| [soulmujoco/EditableImage2PPTSkill](https://github.com/soulmujoco/EditableImage2PPTSkill) | 用于将幻灯片截图或导出的幻灯片图片重建为可编辑 PowerPoint 的 Codex skill，支持可编辑文本、原生形状、素材提取和 QA 辅助。 | 转换, 图片式, PPTX-native, 自动化 | 可编辑 | Skill | 81 |
| [Morgensonne/EditDeck](https://github.com/Morgensonne/EditDeck) | 端到端演示工作流，可生成幻灯片图片、标准 PPTX 和完全可编辑 PPTX，并支持从既有幻灯片图片重建可编辑 deck。 | 转换, 图片式, PPTX-native, 自动化 | 可编辑 | 否 | 1,195 |
| [Tansuo2021/OCRPDF-TO-PPT](https://github.com/Tansuo2021/OCRPDF-TO-PPT) | 将图片和 PDF 页面转换为可编辑 PowerPoint，通过在幻灯片背景上叠加 OCR 文本框实现文本编辑。 | 转换, PDF, OCR, PPTX-native | 部分可编辑 | 否 | 472 |
| [ShapeCrawler/ShapeCrawler](https://github.com/ShapeCrawler/ShapeCrawler) | 基于 Open XML SDK API 读取、创建和修改 PowerPoint 文件的 .NET 库。 | 库, PPTX-native, 自动化, .NET | 可编辑 | 否 | 450 |
| [Daniel-Siae/image2pptx](https://github.com/Daniel-Siae/image2pptx) | 使用 PaddleOCR-VL 将文档图片解析为结构化 OCR 数据，并重建包含文本框、表格和图片块的可编辑 PPTX。 | 转换, 图片式, OCR, PPTX-native | 可编辑 | 否 | 26 |
| [JadeLiu-tech/px-image2pptx](https://github.com/JadeLiu-tech/px-image2pptx) | 通过 OCR、文字遮罩、图像修复和 python-pptx 重建，将静态幻灯片图片转换为带可编辑文本层的 PPTX。 | 转换, 图片式, OCR, PPTX-native | 部分可编辑 | 否 | 41 |
| [yingkitw/ppt-rs](https://github.com/yingkitw/ppt-rs) | Rust PPTX 库和 CLI，支持 Markdown 转 PPTX、HTML 转 PPTX、PPTX 转 HTML、图片导出和 MCP 工作流。 | 库, PPTX-native, 转换, MCP | 可编辑 | MCP | 55 |
| [abdelkrimkr/html2pptx](https://github.com/abdelkrimkr/html2pptx) | Node.js CLI 和库，可将 HTML 文件转换为 PowerPoint，把文本、图片、SVG 和 CSS 布局映射为 PPTX 对象。 | HTML-first, 转换, PPTX-native, 库 | 可编辑 | 否 | 25 |
| [supercurses/powerpoint](https://github.com/supercurses/powerpoint) | 专注 PowerPoint 的 MCP server，基于 python-pptx 创建演示文稿，是 PPT MCP 生态中的早期基线项目。 | MCP, 自动化, PPTX-native, PowerPoint | 可编辑 | MCP | 145 |
| [Ayushmaniar/powerpoint-mcp](https://github.com/Ayushmaniar/powerpoint-mcp) | 基于 pywin32 和 COM 自动化的 Windows PowerPoint MCP server，用于控制本机 PowerPoint。 | MCP, 自动化, PowerPoint, COM | 可编辑 | MCP | 135 |
| [daekeun-ml/ppt-translator](https://github.com/daekeun-ml/ppt-translator) | PowerPoint 翻译 CLI 和 MCP server，可在使用 Amazon Bedrock 翻译 PPTX 内容时保留版式和结构。 | MCP, Translation, 自动化, PPTX-native | 可编辑 | MCP | 73 |
| [theWDY/office-editor-mcp](https://github.com/theWDY/office-editor-mcp) | Office 文档 MCP server，在 Word 和 Excel 工作流之外明确支持 PowerPoint 创建与编辑。 | MCP, 自动化, PowerPoint, Office | 可编辑 | MCP | 93 |
| [ferdinandobons/brand-docs](https://github.com/ferdinandobons/brand-docs) | Office 模板自动化 skills，可提取可复用品牌 profile，并通过确定性与视觉 QA 生成同格式 PowerPoint、Word 和 Excel 文件。 | 模板, 自动化, PPTX-native, QA, Office | 可编辑 | Skill | 319 |
| [ZhiweiWei-NAMI/PPT-Visual-Replica](https://github.com/ZhiweiWei-NAMI/PPT-Visual-Replica) | 图片转可编辑 PowerPoint 的重建 skill，支持语义素材拆分、原生文字与连接线、残差跟踪和失败关闭式交付验证。 | 转换, 图片式, PPTX-native, QA | 可编辑 | Skill | 136 |
| [solider-shuwen/shuttleslide](https://github.com/solider-shuwen/shuttleslide) | 用于 PowerPoint 与 HTML 双向转换的 Python 库和 CLI，支持往返元数据、可编辑 DrawingML 输出及可选 AI 生成与审核。 | 库, 转换, HTML-first, PPTX-native, 自动化 | 可编辑 | Skill | 160 |
| [icebird1998/scientific-illustrator](https://github.com/icebird1998/scientific-illustrator) | Codex plugin，可将科研参考图分阶段重建为可编辑的 PowerPoint、WPS 或 draw.io 对象，并执行检查与修正。 | Plugin, MCP, 自动化, PowerPoint, 转换, QA | 可编辑 | MCP | 1,081 |
| [m3dev/pptx-template](https://github.com/m3dev/pptx-template) | Python PowerPoint 模板引擎和 CLI，可使用 JSON、CSV、Excel 或 Python model 数据填充 PPTX 模板。 | 库, 模板, 自动化, PPTX-native, CLI | 可编辑 | 否 | 119 |
| [pipipi-pikachu/pptxtojson](https://github.com/pipipi-pikachu/pptxtojson) | 浏览器优先的 PPTX parser，可将幻灯片、元素、资源、主题和演讲备注转换为供编辑与 AI 文档工作流使用的结构化 JSON。 | 库, 转换, PPTX, Parser | 未确认 | 否 | 460 |
| [ssine/pptx2md](https://github.com/ssine/pptx2md) | PowerPoint 转 Markdown 工具，可为内容处理和 agent 工作流保留层级、列表、格式、图片、表格和演讲备注。 | 转换, Markdown, PPTX, Parser | 未确认 | 否 | 1,286 |

## 收录范围

入选项目应与 AI 辅助演示工作直接相关，例如生成幻灯片、编辑 PPTX、把内容转换为演示文稿、重建可编辑 deck、渲染或验证幻灯片。

分类按主工作流的源表示决定，而不是按最终导出格式决定。能导出 PPTX 不等于属于 PPTX 库生成式；`Skill`、`可编辑 PPTX` 和 `PPTX export` 都只是标签，不能单独决定分类。

GitHub 仓库通常需要至少 25 stars 才能进入主列表。

如果项目只是大仓库、合集仓库或通用 agent 仓库里的一个子目录 / skill，且父级仓库的 stars 不能代表这个 PPT 工作流本身，则不进入主列表。

不收录：

- 没有演示文稿工作流的泛 AI 写作工具。
- 没有幻灯片或 deck 输出的泛图片生成工具。
- 没有 AI、agent 或 PowerPoint 自动化属性的通用幻灯片框架。
- 没有开源仓库或技术工作流的模板市场。
- 已归档、废弃或空仓库。

## 贡献

欢迎提交 PR。推荐项目前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。如果发现分类、描述或链接有问题，可以通过 [Issue](https://github.com/ningzimu/awesome-ai-ppt/issues) 反馈。

## 贡献者

感谢所有参与维护和改进这个项目的人。

<a href="https://github.com/ningzimu/awesome-ai-ppt/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ningzimu/awesome-ai-ppt" alt="Contributors">
</a>
