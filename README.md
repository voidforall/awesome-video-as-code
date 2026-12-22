# Awesome Video as Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <a href="assets/trailer.mp4"><img src="assets/trailer-teaser.gif" width="720" alt="Trailer excerpt: shader code beside its live render of a starfield, the Milky Way, and nebulae; the render fills the frame, then the stars gather into the title Awesome Video as Code"></a>
  <br>
  <sub><a href="assets/trailer.mp4"><b>▶ Watch the full trailer in 2560×1440 at 60 fps</b></a> · It is itself video as code: an AI agent wrote it as <a href="trailer/">HTML and a GLSL deep-space shader</a>, and a <a href="trailer/render.mjs">zero-dependency script</a> rendered it with headless Chrome and FFmpeg.</sub>
</p>

> Curated tools, agent skills, production workflows, source-available showcases, and research for creating videos with code written or directed by AI agents.

**English** · [简体中文](README.zh-CN.md)

Video as code treats executable source as the visual medium: an agent writes HTML, Canvas, SVG, React, TypeScript, or Python, and a browser or rendering engine turns it into video. This list focuses on that inspectable, programmable workflow. Tools that orchestrate pixel-generating video models are included only when their agent or pipeline design is directly useful to video-as-code practitioners.

## Contents

- [Start Here](#start-here)
- [Frameworks and Renderers](#frameworks-and-renderers)
- [Agent Skills and Tooling](#agent-skills-and-tooling)
- [MCP Servers and Integrations](#mcp-servers-and-integrations)
- [Production Pipeline](#production-pipeline)
- [Showcases](#showcases)
- [Research](#research)
- [Benchmarks](#benchmarks)
- [Learning](#learning)

## Start Here

<table>
  <thead>
    <tr><th>If you want to…</th><th>Start with…</th></tr>
  </thead>
  <tbody>
    <tr><td>Build videos with ordinary HTML, CSS, and JavaScript</td><td>Frameworks and Renderers</td></tr>
    <tr><td>Compose videos as React components</td><td>Frameworks and Renderers</td></tr>
    <tr><td>Create technical or mathematical animation</td><td>Frameworks and Renderers</td></tr>
    <tr><td>Give an agent a specialized video-making workflow</td><td>Agent Skills and Tooling</td></tr>
    <tr><td>Add audio, captions, assets, or automated rendering</td><td>Production Pipeline</td></tr>
    <tr><td>Learn from complete projects with public source code</td><td>Showcases</td></tr>
    <tr><td>Measure how well agents make videos with code</td><td>Benchmarks</td></tr>
  </tbody>
</table>

The core path is **brief → agent → executable visual code → deterministic renderer → video file**. Generated-video APIs, stock-footage assembly, and screen recording are adjacent paths, not the primary scope of this list.

<table>
  <thead>
    <tr><th>Label</th><th>Meaning</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Code-rendered</strong></td><td>Code defines the frames or scene graph; a browser or graphics engine produces the pixels.</td></tr>
    <tr><td><strong>Hybrid</strong></td><td>Code assembles ordinary media and may optionally include model-generated assets.</td></tr>
    <tr><td><strong>Pipeline</strong></td><td>Supporting infrastructure for capture, timelines, transcription, encoding, or delivery.</td></tr>
  </tbody>
</table>

## Frameworks and Renderers

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/frameworks.en.dark.svg">
    <img src="assets/diagrams/frameworks.en.svg" width="100%" alt="Decision tree: What is the video mostly made of? Math or technical diagrams leads to a language choice: Python for Manim Community, or TypeScript for Motion Canvas when animation is synced to voice-over. UI, type and motion graphics leads to how the agent will write it: React for Remotion (check its license), plain HTML for HyperFrames, or templates in an app for Revideo. Generative art or 3D leads to p5.js or Three.js captured in a browser renderer. Existing footage leads to MoviePy, a hybrid tool.">
  </picture>
</p>

- [Remotion](https://github.com/remotion-dev/remotion) - Code-rendered React framework, Studio, player, and rendering stack for programmatic video; source-available under the Remotion License.
- [HyperFrames](https://github.com/heygen-com/hyperframes) - Code-rendered HTML video framework with seekable animation adapters and deterministic Chrome-and-FFmpeg rendering.
- [Motion Canvas](https://github.com/motion-canvas/motion-canvas) - Code-rendered TypeScript framework and real-time editor for explanatory vector animations synchronized with voice-over.
- [Manim Community](https://github.com/ManimCommunity/manim) - Code-rendered Python engine for precise mathematical and technical animations.
- [Revideo](https://github.com/midrender/revideo) - Code-rendered TypeScript framework with parameterized templates, a player, and headless rendering for video applications.
- [MoviePy](https://github.com/Zulko/moviepy) - Hybrid Python library for scripted cutting, compositing, effects, titles, and encoding.
- [p5.js](https://github.com/processing/p5.js) - Code-rendered creative-coding library for Canvas and WebGL visuals that can be captured frame by frame.
- [Three.js](https://github.com/mrdoob/three.js) - Code-rendered JavaScript 3D engine for WebGL scenes that can be captured by browser-based video renderers.
- [MyLecture](https://github.com/touhid314/mylecture) - Code-rendered Windows and macOS studio where connected AI agents author editable HTML/SVG scenes with time-based playback, local narration, and MP4 export; source-available under CC BY-NC 4.0.

## Agent Skills and Tooling

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/skills.en.dark.svg">
    <img src="assets/diagrams/skills.en.svg" width="100%" alt="Decision tree: What should the skill give your agent? Knowing a framework you already use leads to Remotion Agent Skills for Remotion or HyperFrames Skills for HyperFrames. Making one kind of video well leads to Video Shotcraft for promos from product pages, brag for a launch video for a repo, Motion Skills, Claude Motion Design, or Videowright for explainers and motion graphics, and Anidoodle for hand-drawn animation. A full studio with voice and footage leads to the hybrid Claude Code Video Toolkit or OpenMontage, which may call paid APIs. Editing and exporting existing video leads to the pipeline tool ffmpeg-skill.">
  </picture>
</p>

- [Remotion Agent Skills](https://github.com/remotion-dev/skills) - Code-rendered first-party agent instructions for composition, animation, audio, captions, transitions, and rendering with Remotion.
- [HyperFrames Skills](https://github.com/heygen-com/hyperframes/tree/main/skills) - Code-rendered first-party skills for planning, creating, checking, previewing, editing, and rendering HyperFrames projects.
- [Claude Code Video Toolkit](https://github.com/digitalsamba/claude-code-video-toolkit) - Hybrid agent workspace combining Remotion, FFmpeg, browser recording, transcription, voice, music, and generated assets.
- [Motion Skills](https://github.com/iart-ai/motion-skills) - Code-rendered installable skills for kinetic type, explainers, data visualization, short-form video, WebGL, and Manim.
- [Claude Motion Design](https://github.com/howseen-ai/claude-motion-design) - Code-rendered skill and examples for creating motion graphics in HTML and rendering them with Playwright and FFmpeg.
- [Videowright](https://github.com/scosman/videowright) - Code-rendered coding-agent workflow for assembling animated explainer videos from structured plans and source-controlled assets.
- [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) - Code-rendered Claude Code and Codex skill that captures real product pages, storyboards them from a library of shot recipes, and renders product promos as editable Remotion projects.
- [Anidoodle](https://github.com/alexgreensh/anidoodle) - Code-rendered agent skill and plugin for hand-drawn illustrations, loops, launch videos, and scored films in dozens of styles, with code-synthesized music and Playwright, Remotion, or HyperFrames output.
- [brag](https://github.com/latent-spaces/brag) - Code-rendered agent skill that turns a finished project into a short launch video by planning the story, writing a composition brief, and rendering it with HyperFrames, bundled music, and optional narration.
- [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) - Hybrid agent-orchestrated production system whose YAML pipelines, skill files, and Python tools compose scenes with Remotion, HyperFrames, and FFmpeg from archival footage, stock media, or optional generated assets.
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) - Pipeline skill and MCP server giving coding agents local FFmpeg tools with machine-readable contracts for cutting, captions, reframing, loudness, delivery checks, and platform exports.
- [Launchry Skills](https://launchry.dev/install/agent.md) - Versioned video production skills that guide a coding agent from product briefs and UI captures to editable launch-video projects and rendered previews.
- [awesome-videos-md](https://github.com/VideoAEO/awesome-videos-md) - Hybrid collection of 37 `VIDEO.md` style guides that walk a coding agent through a script, a storyboard and a Python and FFmpeg render in one editing style, with optional generated images and voice.

## MCP Servers and Integrations

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/mcp.en.dark.svg">
    <img src="assets/diagrams/mcp.en.svg" width="100%" alt="Decision tree: What should the agent control over MCP? A timeline editor you also use by hand leads to Pireel or OpenChatCut, where you keep GUI control. Recording a real app leads to OpenVidStudio. Recreating a reference reel leads to mimic-mcp. These are hybrid tools. A 3D scene leads to the code-rendered Blender MCP.">
  </picture>
</p>

- [Pireel](https://github.com/pireel/pireel) - Hybrid timeline editor whose agent plugin lets MCP-capable agents edit cuts, captions, graphics, audio, and exports while a person retains GUI control.
- [OpenVidStudio](https://github.com/AnayDhawan/openvidstudio) - Hybrid MCP workflow that captures a real application with Playwright and composes product footage with Remotion.
- [mimic-mcp](https://github.com/pouyashahrdami/mimic-mcp) - Hybrid MCP server that analyzes a reference reel, scaffolds a Remotion project from supplied footage, renders it, and performs a visual review.
- [Blender MCP](https://github.com/ahujasid/mcp-for-blender) - Code-rendered community integration that lets language models control Blender scenes and render conventional 3D animation.
- [OpenChatCut](https://github.com/0xsline/OpenChatCut) - Hybrid local-first conversational video editor whose MCP server and agent skills let coding agents edit a multitrack timeline through reviewable draft sessions before Remotion and FFmpeg export.
- [CutVoke](https://github.com/frankShan001/CutVoke) - Hybrid local-first desktop video editor whose built-in MCP server, CLI, and agent skill let coding agents cut, caption, and add effects on a non-destructive multitrack timeline that a person then finishes by hand, with FFmpeg export.
- [Montage (trymontage.ai)](https://trymontage.ai/docs) - Hybrid hosted MCP server for rendering HTML/GSAP motion graphics and FFmpeg edits in the cloud and revising cuts from frame-specific feedback.
- [OpenAssets-3D](https://github.com/WhyTan00/openassets-3d) - Code-rendered Three.js assets for HyperFrames and Remotion. The MCP server returns deterministic TypeScript source and the CLI copies it into a project.
- [Vidmoat](https://developer.vidmoat.com/developer) - Hybrid web editor with MCP and REST access for editing a shared timeline, previewing frames, and rendering MP4s. Live keys require a paid plan.

## Production Pipeline

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/pipeline.en.dark.svg">
    <img src="assets/diagrams/pipeline.en.svg" width="100%" alt="Decision tree: Which step of the pipeline do you need? Encoding, mixing, or converting depends on where it runs: FFmpeg on the command line or a server, ffmpeg.wasm in the browser. Captions from speech depend on whether you need word-level timing: Whisper if not, WhisperX if so. Handing the timeline to an editor leads to OpenTimelineIO.">
  </picture>
</p>

- [FFmpeg](https://ffmpeg.org/) - Pipeline toolkit for encoding, muxing, filtering, audio mixing, probing, and format conversion.
- [OpenTimelineIO](https://github.com/AcademySoftwareFoundation/OpenTimelineIO) - Pipeline interchange format and API for editorial timelines, clips, tracks, transitions, and adapters.
- [Whisper](https://github.com/openai/whisper) - Pipeline speech-recognition model and reference implementation for producing transcripts for subtitle workflows.
- [WhisperX](https://github.com/m-bain/whisperX) - Pipeline transcription tool with word-level alignment and optional diarization for caption timing.
- [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) - Pipeline WebAssembly port of FFmpeg for browser-side media conversion and assembly.

## Showcases

Projects in this section publish source code, prompts, or production notes that reveal how the video was made.

- [PDoomVideo](https://github.com/JohnHeibel/PDoomVideo) - Code-rendered music video project with p5.js and p5.brush source, a storyboard, an animation guide, and a browser renderer.
- [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) - Code-rendered starter project with p5.js rendering, a hand-painted character, reusable emotional performances, and coding-agent instructions.
- [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) - Code-rendered collection of short films paired with reusable visual-style prompts and directing guidance.
- [Zero to Product Video Hero](https://github.com/specstoryai/zero-to-product-video-hero) - Code-rendered Remotion project publishing the composition source, output, production plan, and agent conversation for a product video.
- [MG Styles 15](https://github.com/Vincentwei1021/mg-styles-15) - Code-rendered gallery of fifteen short motion-design films, each published with its full prompt, frame-by-frame web source, code-synthesized soundtrack, and a shared headless-Chrome renderer.

## Research

- [Manimator: Transforming Research Papers into Visual Explanations](https://arxiv.org/abs/2507.14306) - Code-rendered two-stage system that turns papers or prompts into structured scenes and executable Manim code.
- [Training and Agentic Inference Strategies for LLM-Based Manim Animation Generation](https://arxiv.org/abs/2604.18364) - Code-rendered study of supervised training, reinforcement learning, renderer feedback, documentation retrieval, and evaluation for text-to-Manim systems.
- [LLM2Manim: Pedagogy-Aware AI Generation of STEM Animations](https://arxiv.org/abs/2604.05266) - Code-rendered human-in-the-loop pipeline using constrained prompts, symbol consistency, targeted regeneration, narration, and expert review.
- [PhysicsSolutionAgent](https://arxiv.org/abs/2601.13453) - Code-rendered agent that produces multi-minute Manim explanations and iteratively checks them with quantitative rules and visual-model feedback.

## Benchmarks

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/benchmarks.en.dark.svg">
    <img src="assets/diagrams/benchmarks.en.svg" width="100%" alt="Decision tree: What do you want to measure? Agents making finished videos depends on how videos are judged: VibeVideoBench for rubrics and VLM judges, Code2Video Bench for pairwise Elo. Models writing animation code depends on the target: for Manim, ManiBench when API correctness matters most, TheoremExplainBench for long-form explanations, and Code2Video and MMMC for teaching effect; for spatial layout, PRISM. Rebuilding code from video leads to Animation2Code.">
  </picture>
</p>

- [VibeVideoBench](https://github.com/vibevideobench/VibeVideoBench) - Code-rendered benchmark of 239 bilingual tasks across 12 categories in which multimodal agents must produce finished videos with sound using only code, scored by task-specific rubrics and VLM judge panels.
- [Code2Video Bench](https://www.heygen.com/research/introducing-code2video-benchmark) - Code-rendered benchmark from HeyGen and Kaggle in which agents turn design briefs into HyperFrames compositions, ranked by pairwise Elo comparisons on a public leaderboard.
- [PRISM](https://arxiv.org/abs/2605.19382) - Code-rendered benchmark of 10,372 instruction-code pairs for programmatic knowledge-visualization videos that separates execution success from spatial-layout correctness across full animations.
- [ManiBench](https://github.com/nabin2004/ManiBench) - Code-rendered benchmark for Manim CE code generation that measures executability, deprecated-API hallucinations, and drift between the intended narrative and the rendered animation.
- [Code2Video and MMMC](https://github.com/showlab/Code2Video) - Code-rendered planner-coder-critic agent for Manim educational videos, paired with the MMMC benchmark and the TeachQuiz knowledge-transfer metric.
- [TheoremExplainBench](https://arxiv.org/abs/2502.19400) - Code-rendered benchmark of 240 STEM theorems for evaluating long-form Manim explanation videos from planning and coding agents with five automatic metrics.
- [Animation2Code](https://anya-ji.github.io/animation2code-website) - Code-rendered benchmark of 1,069 web animation videos paired with HTML, CSS, and JavaScript for evaluating how well models reconstruct animation code from video.

## Learning

- [Remotion Documentation](https://www.remotion.dev/docs/) - Official introduction to creating React compositions, previewing them in Remotion Studio, and rendering video.
- [Remotion Agent Skills Guide](https://www.remotion.dev/docs/ai/skills) - Official guide to Remotion's creation, editing, rendering, captioning, multimedia, and application-building skills.
- [HyperFrames Quickstart](https://hyperframes.heygen.com/quickstart) - Official walkthrough for creating and rendering a deterministic HTML composition with an agent or by hand.
- [HyperFrames Prompt Guide](https://hyperframes.heygen.com/guides/prompting) - First-party guidance for writing briefs, supplying context, iterating with motion vocabulary, and avoiding common failures.
- [Motion Canvas Quickstart](https://motioncanvas.io/docs/quickstart/) - Official introduction to scenes, generator functions, real-time preview, and rendering.
- [Manim Example Gallery](https://docs.manim.community/en/stable/examples.html) - Official gallery pairing rendered mathematical animations with the Python source that produced them.
- [Video Studio: Remotion and HyperFrames](https://pashavin.ru/blog/video-studio-remotion-hyperframes-reels) - Compares rendering the same vertical clip with React and HTML, including caption timing and contrast fixes (in Russian).

## Related Lists

- [Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) - Model-specific gallery of prompts, source posts, and live remakes for Claude Opus 5.5 video experiments.
- [Awesome Claude 5.5 Videos](https://github.com/athemeroy/awesome-claude-5-5-videos) - Source-linked catalog that records prompts, tools, production evidence, and model variants.
- [Awesome Creative Coding](https://github.com/terkelg/awesome-creative-coding) - Creative-coding tools, frameworks, books, tutorials, and communities across visual media.
- [Awesome Web Animation](https://github.com/sergey-pimenov/awesome-web-animation) - Browser animation libraries and learning resources for SVG, CSS, Canvas, JavaScript, and React.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) before submitting a resource. If this list saved you some searching, a star helps other people find it.
