# Awesome Video as Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <a href="assets/trailer.mp4"><img src="assets/trailer-teaser.gif" width="720" alt="预告片片段：着色器代码与实时渲染的星空、银河和星云并排展示；画面铺满全屏后，星星汇聚成标题 Awesome Video as Code"></a>
  <br>
  <sub><a href="assets/trailer.mp4"><b>▶ 观看 2560×1440 · 60 fps 完整预告片</b></a> · 它本身就是 video as code：由 AI agent 写成 <a href="trailer/">HTML 与 GLSL 深空着色器</a>，再用<a href="trailer/render.mjs">零依赖脚本</a>驱动无头 Chrome 和 FFmpeg 渲染。</sub>
</p>

> 精选用 AI agent 编写或指导代码来生成视频的工具、技能、生产管线、开源案例与研究。

[English](README.md) · **简体中文**

Video as code 把可执行代码当作视觉媒介：agent 编写 HTML、Canvas、SVG、React、TypeScript 或 Python，再由浏览器或渲染引擎生成视频。本列表关注这种可检查、可编程的工作流。只有当 agent 或管线设计对 video-as-code 实践有直接价值时，才会收录调用像素生成视频模型的工具。

## 目录

- [从这里开始](#从这里开始)
- [框架与渲染器](#框架与渲染器)
- [Agent 技能与工具](#agent-技能与工具)
- [MCP 服务与集成](#mcp-服务与集成)
- [生产管线](#生产管线)
- [开源案例](#开源案例)
- [研究](#研究)
- [基准评测](#基准评测)
- [学习资料](#学习资料)
- [相关列表](#相关列表)

## 从这里开始

| 如果你想…… | 从这里开始…… |
| --- | --- |
| 用普通 HTML、CSS 和 JavaScript 制作视频 | [框架与渲染器](#框架与渲染器) |
| 像编写 React 组件一样编排视频 | [框架与渲染器](#框架与渲染器) |
| 制作技术讲解或数学动画 | [框架与渲染器](#框架与渲染器) |
| 给 agent 安装专门的视频制作工作流 | [Agent 技能与工具](#agent-技能与工具) |
| 加入音频、字幕、素材或自动渲染 | [生产管线](#生产管线) |
| 从公开源码的完整项目中学习 | [开源案例](#开源案例) |
| 评测 agent 用代码制作视频的能力 | [基准评测](#基准评测) |

核心路径是 **brief → agent → 可执行视觉代码 → 确定性渲染器 → 视频文件**。生成式视频 API、素材拼接和录屏属于相邻路径，不是本列表的主要范围。

| 标签 | 含义 |
| --- | --- |
| **代码渲染** | 代码定义帧或场景图，再由浏览器或图形引擎生成像素。 |
| **混合管线** | 代码组合普通媒体素材，也可能选择性使用模型生成的素材。 |
| **基础设施** | 用于捕获、时间线、转录、编码或交付的配套工具。 |

## 框架与渲染器

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/frameworks.zh.dark.svg">
    <img src="assets/diagrams/frameworks.zh.svg" width="100%" alt="决策树：视频主要由什么构成？数学或技术图解时，再看用什么语言：Python 选 Manim Community，TypeScript 选 Motion Canvas（适合与旁白同步）。界面、文字与动效时，再看 agent 用什么方式来写：React 组件选 Remotion（注意许可证），普通 HTML 选 HyperFrames，应用内模板选 Revideo。生成艺术或 3D 选 p5.js 或 Three.js，并用浏览器渲染器录制。处理现有素材选混合管线工具 MoviePy。">
  </picture>
</p>

- [Remotion](https://github.com/remotion-dev/remotion) - 基于 React 的代码渲染框架，包含 Studio、播放器和程序化视频渲染工具；采用 source-available 的 Remotion License。
- [HyperFrames](https://github.com/heygen-com/hyperframes) - 面向 HTML 视频的代码渲染框架，支持可 seek 动画适配器，以及基于 Chrome 和 FFmpeg 的确定性渲染。
- [Motion Canvas](https://github.com/motion-canvas/motion-canvas) - TypeScript 代码渲染框架与实时编辑器，适合制作与旁白同步的矢量讲解动画。
- [Manim Community](https://github.com/ManimCommunity/manim) - 用于精确制作数学和技术动画的 Python 代码渲染引擎。
- [Revideo](https://github.com/midrender/revideo) - TypeScript 代码渲染框架，提供参数化模板、播放器和面向视频应用的无头渲染。
- [MoviePy](https://github.com/Zulko/moviepy) - 用 Python 编写剪辑、合成、特效、标题和编码流程的混合媒体库。
- [p5.js](https://github.com/processing/p5.js) - 面向 Canvas 和 WebGL 的创意编程库，可由浏览器渲染器逐帧捕获。
- [Three.js](https://github.com/mrdoob/three.js) - 用于 WebGL 场景的 JavaScript 3D 引擎，可配合浏览器视频渲染器使用。
- [MyLecture](https://github.com/touhid314/mylecture) - 代码渲染的 Windows 和 macOS 视频工作室；连接的 AI agent 编写可编辑的 HTML/SVG 场景，支持按时间定位的播放、本地旁白和 MP4 导出；源代码可查阅，采用 CC BY-NC 4.0 非商业许可。

## Agent 技能与工具

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/skills.zh.dark.svg">
    <img src="assets/diagrams/skills.zh.svg" width="100%" alt="决策树：想让技能给 agent 带来什么？掌握已在用的框架时，Remotion 选 Remotion Agent Skills，HyperFrames 选 HyperFrames Skills。做好某一类视频时，基于产品页面的宣传片选 Video Shotcraft，为项目做发布短片选 brag，讲解与动效选 Motion Skills、Claude Motion Design 或 Videowright，手绘动画选 Anidoodle。需要带配音与素材的完整工作室时，选混合管线的 Claude Code Video Toolkit 或 OpenMontage，可能调用付费 API。剪辑与导出现有视频时，选基础设施工具 ffmpeg-skill。">
  </picture>
</p>

- [Remotion Agent Skills](https://github.com/remotion-dev/skills) - Remotion 官方 agent 指令，覆盖构图、动画、音频、字幕、转场和渲染。
- [HyperFrames Skills](https://github.com/heygen-com/hyperframes/tree/main/skills) - HyperFrames 官方技能，覆盖规划、创作、检查、预览、编辑和渲染。
- [Claude Code Video Toolkit](https://github.com/digitalsamba/claude-code-video-toolkit) - 结合 Remotion、FFmpeg、浏览器录制、转录、语音、音乐和生成素材的 agent 工作区。
- [Motion Skills](https://github.com/iart-ai/motion-skills) - 面向动态文字、讲解视频、数据可视化、短视频、WebGL 和 Manim 的可安装技能包。
- [Claude Motion Design](https://github.com/howseen-ai/claude-motion-design) - 使用 HTML 制作动效并通过 Playwright 和 FFmpeg 渲染的技能与示例。
- [Videowright](https://github.com/scosman/videowright) - 让 coding agent 根据结构化计划与版本控制素材制作动画讲解视频的工作流。
- [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) - 面向 Claude Code 和 Codex 的技能，截取真实产品页面、按镜头配方库编排分镜，并将产品宣传片渲染为可编辑的 Remotion 工程。
- [Anidoodle](https://github.com/alexgreensh/anidoodle) - 以代码绘制多种手绘风格插画、循环动画、发布视频和配乐短片的 agent 技能与插件，音乐由代码合成，可输出到 Playwright、Remotion 或 HyperFrames。
- [brag](https://github.com/latent-spaces/brag) - 把刚完成的项目做成发布短片的 agent 技能：规划叙事、撰写构图简报，再用 HyperFrames 渲染，并附带配乐和可选旁白。
- [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) - 由 agent 编排的视频生产系统，以 YAML 管线、技能文件和 Python 工具调用 Remotion、HyperFrames 与 FFmpeg，基于档案素材、图库素材或可选的生成式素材合成画面。
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) - 为 coding agent 提供本地 FFmpeg 工具的技能与 MCP 服务，工具附机器可读的接口约定，覆盖剪辑、字幕、画幅适配、响度、交付检查和平台导出。
- [Launchry Skills](https://launchry.dev/install/agent.md) - 按版本提供发布视频制作技能，指导 coding agent 用产品简报和实际界面截图或录屏制作可编辑工程与渲染预览。

## MCP 服务与集成

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/mcp.zh.dark.svg">
    <img src="assets/diagrams/mcp.zh.svg" width="100%" alt="决策树：agent 要通过 MCP 控制什么？人机共用的时间线编辑器选 Pireel 或 OpenChatCut，人保留界面控制权。录制真实应用选 OpenVidStudio。复刻参考短片选 mimic-mcp。以上都是混合管线工具。3D 场景选代码渲染的 Blender MCP。">
  </picture>
</p>

- [Pireel](https://github.com/pireel/pireel) - 混合型时间线编辑器，其 agent 插件允许 MCP agent 编辑剪辑、字幕、图形、音频和导出，同时由人保留 GUI 控制。
- [OpenVidStudio](https://github.com/AnayDhawan/openvidstudio) - 用 Playwright 捕获真实应用，并通过 Remotion 合成产品演示的混合型 MCP 工作流。
- [mimic-mcp](https://github.com/pouyashahrdami/mimic-mcp) - 分析参考视频、从给定素材搭建 Remotion 项目、渲染并进行视觉复核的混合型 MCP 服务。
- [Blender MCP](https://github.com/ahujasid/mcp-for-blender) - 允许语言模型控制 Blender 场景并渲染传统 3D 动画的社区集成。
- [OpenChatCut](https://github.com/0xsline/OpenChatCut) - 本地优先的对话式视频编辑器，通过 MCP 服务和 agent 技能让 coding agent 以可审阅的草稿会话编辑多轨时间线，再用 Remotion 和 FFmpeg 导出。
- [CutVoke](https://github.com/frankShan001/CutVoke) - 混合型本地优先桌面视频编辑器，内置 MCP 服务、CLI 和 agent 技能，让 coding agent 在非破坏性多轨时间线上剪辑、加字幕和特效，再由人在同一时间线上手动完成，并通过 FFmpeg 导出。
- [Montage (trymontage.ai)](https://trymontage.ai/docs) - 混合型托管 MCP 服务，支持在云端渲染 HTML/GSAP 动效和 FFmpeg 剪辑，并根据逐帧批注修改视频。
- [OpenAssets-3D](https://github.com/WhyTan00/openassets-3d) - 适用于 HyperFrames 和 Remotion 的 Three.js 代码渲染素材库。MCP 服务返回可确定性渲染的 TypeScript 源码，CLI 可将源码复制到项目中。
- [Vidmoat](https://developer.vidmoat.com/developer) - 混合型网页视频编辑器，支持通过 MCP 和 REST 接口编辑共享时间线、预览画面并渲染 MP4。正式密钥需付费订阅。

## 生产管线

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/pipeline.zh.dark.svg">
    <img src="assets/diagrams/pipeline.zh.svg" width="100%" alt="决策树：需要管线中的哪一步？编码、混音或转换时看在哪里运行：命令行或服务器选 FFmpeg，浏览器内选 ffmpeg.wasm。从语音生成字幕时看是否需要逐词时间轴：不需要选 Whisper，需要选 WhisperX。把时间线交给剪辑软件选 OpenTimelineIO。">
  </picture>
</p>

- [FFmpeg](https://ffmpeg.org/) - 用于编码、封装、滤镜、音频混合、媒体探测和格式转换的基础工具。
- [OpenTimelineIO](https://github.com/AcademySoftwareFoundation/OpenTimelineIO) - 面向剪辑时间线、片段、轨道、转场和适配器的交换格式与 API。
- [Whisper](https://github.com/openai/whisper) - 可为字幕工作流生成转录文本的语音识别模型与参考实现。
- [WhisperX](https://github.com/m-bain/whisperX) - 支持词级对齐和可选说话人分离的转录工具，适合精确字幕计时。
- [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) - 在浏览器中完成媒体转换与合成的 FFmpeg WebAssembly 移植版。

## 开源案例

本节项目会公开源码、prompt 或制作说明，使读者能够了解视频的实际制作方式。

- [PDoomVideo](https://github.com/JohnHeibel/PDoomVideo) - 使用 p5.js 与 p5.brush 的代码渲染 MV，公开了源码、分镜、动画指南和浏览器渲染器。
- [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) - 基于 p5.js 的代码渲染起步项目，包含手绘角色、可复用的情绪表演和 coding agent 指令。
- [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) - 代码制作的短片合集，并公开了可复用的视觉风格 prompt 和导演指导。
- [Zero to Product Video Hero](https://github.com/specstoryai/zero-to-product-video-hero) - 公开产品视频构图源码、成片、制作计划和 agent 对话的 Remotion 项目。
- [MG Styles 15](https://github.com/Vincentwei1021/mg-styles-15) - 15 种动效设计风格的短片合集，每部都公开完整 prompt、逐帧绘制的网页源码和代码合成的配乐，并附共用的无头 Chrome 渲染器。

## 研究

- [Manimator: Transforming Research Papers into Visual Explanations](https://arxiv.org/abs/2507.14306) - 将论文或 prompt 转换为结构化场景和可执行 Manim 代码的两阶段系统。
- [Training and Agentic Inference Strategies for LLM-Based Manim Animation Generation](https://arxiv.org/abs/2604.18364) - 研究文本到 Manim 系统的监督训练、强化学习、渲染器反馈、文档检索和评测方法。
- [LLM2Manim: Pedagogy-Aware AI Generation of STEM Animations](https://arxiv.org/abs/2604.05266) - 使用受约束 prompt、符号一致性、局部重生成、旁白和专家复核的人机协同管线。
- [PhysicsSolutionAgent](https://arxiv.org/abs/2601.13453) - 生成多分钟 Manim 讲解，并通过定量规则和视觉模型反馈迭代检查的 agent。

## 基准评测

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/benchmarks.zh.dark.svg">
    <img src="assets/diagrams/benchmarks.zh.svg" width="100%" alt="决策树：想评测什么？评测 agent 做出完整视频时看评判方式：评分细则与 VLM 评审选 VibeVideoBench，两两对比 Elo 选 Code2Video Bench。评测模型编写动画代码时看目标：Manim 方向最关心 API 正确性选 ManiBench，关心长篇讲解选 TheoremExplainBench，关心教学效果选 Code2Video and MMMC；空间布局选 PRISM。从视频还原代码选 Animation2Code。">
  </picture>
</p>

- [VibeVideoBench](https://github.com/vibevideobench/VibeVideoBench) - 包含 12 类、239 个中英双语任务，要求多模态 agent 仅用代码产出带声音的完整视频，并以任务专属评分细则和 VLM 评审组打分的基准。
- [Code2Video Bench](https://www.heygen.com/research/introducing-code2video-benchmark) - HeyGen 与 Kaggle 推出的基准，由 agent 将设计简报写成 HyperFrames 构图，并通过两两对比的 Elo 公开排行。
- [PRISM](https://arxiv.org/abs/2605.19382) - 包含 10,372 组指令-代码对的程序化知识可视化视频基准，将代码可执行性与整段动画的空间布局正确性分开评估。
- [ManiBench](https://github.com/nabin2004/ManiBench) - 面向 Manim CE 代码生成的基准，衡量可执行性、过时 API 幻觉，以及预期叙事与实际渲染动画之间的偏离。
- [Code2Video and MMMC](https://github.com/showlab/Code2Video) - 由规划、编码、评审三个 agent 生成 Manim 教学视频的框架，配套 MMMC 基准和 TeachQuiz 知识传递指标。
- [TheoremExplainBench](https://arxiv.org/abs/2502.19400) - 覆盖 240 个 STEM 定理、以五项自动指标评估规划与编码 agent 生成的长篇 Manim 讲解视频的基准。
- [Animation2Code](https://anya-ji.github.io/animation2code-website) - 包含 1,069 段网页动画视频及其 HTML、CSS、JavaScript 实现，用于评估模型从视频还原动画代码能力的基准。

## 学习资料

- [Remotion Documentation](https://www.remotion.dev/docs/) - 从创建 React 构图、使用 Remotion Studio 预览到渲染视频的官方入门文档。
- [Remotion Agent Skills Guide](https://www.remotion.dev/docs/ai/skills) - 介绍 Remotion 创作、编辑、渲染、字幕、多媒体和应用开发技能的官方指南。
- [HyperFrames Quickstart](https://hyperframes.heygen.com/quickstart) - 使用 agent 或手写代码创建并渲染确定性 HTML 构图的官方教程。
- [HyperFrames Prompt Guide](https://hyperframes.heygen.com/guides/prompting) - 关于撰写 brief、提供上下文、使用动效词汇迭代和避免常见错误的官方指南。
- [Motion Canvas Quickstart](https://motioncanvas.io/docs/quickstart/) - 关于场景、生成器函数、实时预览和渲染的官方入门教程。
- [Manim Example Gallery](https://docs.manim.community/en/stable/examples.html) - 把数学动画成片与对应 Python 源码并列展示的官方示例库。
- [Video Studio: Remotion and HyperFrames](https://pashavin.ru/blog/video-studio-remotion-hyperframes-reels) - 对比使用 React 和 HTML 渲染同一段竖屏视频的流程，并介绍字幕定时和对比度修复（俄语）。

## 相关列表

- [Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) - 面向 Claude Opus 5.5 视频实验的模型专题画廊，收录 prompt、原始发布和在线复刻。
- [Awesome Claude 5.5 Videos](https://github.com/athemeroy/awesome-claude-5-5-videos) - 记录 prompt、工具、制作证据和模型版本的来源链接目录。
- [Awesome Creative Coding](https://github.com/terkelg/awesome-creative-coding) - 跨视觉媒介的创意编程工具、框架、书籍、教程和社区。
- [Awesome Web Animation](https://github.com/sergey-pimenov/awesome-web-animation) - 面向 SVG、CSS、Canvas、JavaScript 和 React 的浏览器动画库与学习资料。

## 参与贡献

欢迎贡献。提交资源前，请先阅读[贡献指南](contributing.md)。如果这个列表帮你省下了搜索时间，点个 star 能让更多人找到它。
