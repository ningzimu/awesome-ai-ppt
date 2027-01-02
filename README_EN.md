# Awesome AI PPT

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![CC0](https://img.shields.io/badge/license-CC0-4cc61e.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-%E4%B8%AD%E6%96%87-blue)](README.md)
[![Website](https://img.shields.io/badge/GitHub%20Pages-awesome--ai--ppt-0f9f8f)](https://ningzimu.github.io/awesome-ai-ppt/)
[![Stars](https://img.shields.io/github/stars/ningzimu/awesome-ai-ppt?style=social)](https://github.com/ningzimu/awesome-ai-ppt)

A curated list of open-source projects for AI-assisted presentation generation, PowerPoint automation, PPTX editing, and slide workflow tooling.

This is a curated list, not a dump of every slide-related link. It focuses on GitHub repositories and technical projects that help agents or developers create, edit, convert, or inspect presentations.

Website: https://ningzimu.github.io/awesome-ai-ppt/

## Agent / Skill Access

This repository provides the `awesome-ai-ppt` skill. Tell your AI agent your scenario, source material, and preferences, and it can use this list to recommend the best-fit AI PPT tools. It can also help submit issues, prepare PRs, and contribute to this project with you when you ask.

Tell your AI agent: Install the awesome-ai-ppt skill from https://github.com/ningzimu/awesome-ai-ppt/tree/main/skills/awesome-ai-ppt

Manual install:

```bash
npx -y skills@latest add ningzimu/awesome-ai-ppt \
  --skill awesome-ai-ppt \
  --agent codex \
  --global
```

Examples:

```text
I want to turn a technical article into an editable PPT and care about later editing and automation. Use the awesome-ai-ppt skill to recommend the best-fit AI PPT projects.
Use the awesome-ai-ppt skill to check whether this GitHub project belongs in the list.
```

See the [Agent access page](https://ningzimu.github.io/awesome-ai-ppt/agent/) for details.

## Contents


- [HTML-First Presentation Workflows](#html-first-presentation-workflows)
- [Image-First Presentation Workflows](#image-first-presentation-workflows)
- [PPTX-Native Generation Workflows](#pptx-native-generation-workflows)
- [PPTX Libraries and Automation Infrastructure](#pptx-libraries-and-automation-infrastructure)
- [Scope](#scope)
- [Contributing](#contributing)

## HTML-First Presentation Workflows

Workflows that create HTML, web slides, or page-style presentations first, then export, screenshot, or convert them into PPT outputs.

| Repository | Description | Tags | Editability | Skill | Stars |
| --- | --- | --- | --- | --- | --- |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Skill for creating animation-rich HTML presentations and converting PowerPoint files to web slides. | HTML-first, Conversion, PDF | Source editable | Skill | 35,400 |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | HTML-native design skill for Claude Code covering high-fidelity prototypes, slides, animation, review systems, and MP4 export. | HTML-first, PDF, Video | Partially editable | Skill | 33,138 |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | AI-agent skill for polished HTML slide decks with editorial magazine and Swiss layouts, image prompts, social covers, and a presentation runtime. | HTML-first, Template, Image-based | Source editable | Skill | 31,938 |
| [tw93/Kami](https://github.com/tw93/Kami) | Agent skill with typography rules and document templates, including slides, that renders HTML to PDF or PNG and can export editable PowerPoint. | HTML-first, Template, PDF, MCP | Partially editable | Skill | 13,386 |
| [presenton/presenton](https://github.com/presenton/presenton) | Open-source AI presentation generator and API with PPTX and PDF export. | HTML-first, App, Backend, MCP, Template | Editable | MCP | 12,529 |
| [lewislulu/html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | HTML PPT Studio agent skill with 24 themes, 31 layouts, and 20+ animations for professional web presentations. | HTML-first, Template | Source editable | Skill | 9,593 |
| [1weiho/open-slide](https://github.com/1weiho/open-slide) | Slide framework built for agents, where each page can be represented as a React component and updated by agent feedback. | HTML-first, App, PDF | Source editable | Skill | 10,607 |
| [chuspeeism/dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | Agent skill for browser-editable presentations with multiple visual themes and HTML, PDF, and editable PPTX export. | HTML-first, Editor, Conversion, Template | Editable | Skill | 12,185 |
| [zarazhangrui/beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates) | Agent-oriented library of reusable HTML slide templates with an index and operating guide for selecting and adapting decks. | HTML-first, Template, Agent | Source editable | No | 5,266 |
| [sligter/LandPPT](https://github.com/sligter/LandPPT) | LLM-based presentation generation platform that turns documents into professional decks with templates, styling, and multiple model options. | HTML-first, App, Image-based, PDF, Video | Partially editable | No | 3,677 |
| [allweonedev/presentation-ai](https://github.com/allweonedev/presentation-ai) | Open-source Gamma-style AI presentation generator with themes, editing, and PowerPoint export. | HTML-first, App, Template | Partially editable | No | 3,109 |
| [carnot-tech/jinba-consulting-pptx-skill](https://github.com/carnot-tech/jinba-consulting-pptx-skill) | Consulting-style skill that composes 16:9 HTML slide parts, checks layout rules, prints PDF in Chrome, and converts the deck to editable PowerPoint when requested. | HTML-first, Template, PDF, Conversion | Partially editable | Skill | 1,728 |
| [feimacode/open-design-agent-kit](https://github.com/feimacode/open-design-agent-kit) | Agent design kit for HTML posters, social posts, landing pages, and slide decks, exporting PDF plus image-based or editable PowerPoint. | HTML-first, MCP, PDF, Template, Conversion | Partially editable | Skill | 1,303 |
| [op7418/dsh-guizang-design](https://github.com/op7418/dsh-guizang-design) | DeepSeek Harness plugin whose web-PPT workflow is a packaged snapshot of guizang-ppt-skill and writes one HTML deck, with social-card and page skills under the same design system; licensed under AGPL-3.0. | HTML-first, Plugin, Template | Source editable | Skill | 1,337 |
| [CRui5in/paper-ppt-agent](https://github.com/CRui5in/paper-ppt-agent) | Web app that plans paper PDFs or TeX as SVG slides, reviews the pages, and converts them into editable PowerPoint with python-pptx; it can drive local Claude Code or Codex, includes a PPTist editor, and is licensed under AGPL-3.0. | HTML-first, Academic, Conversion, App, PPTX-native | Editable | No | 1,056 |
| [zengwenliang416/ppt-agent](https://github.com/zengwenliang416/ppt-agent) | Claude plugin invoked as /ppt-agent:ppt that writes 1280x720 Bento Grid SVG slides and an HTML preview. No license file; README.md only names MIT. | HTML-first, Plugin, Template | Source editable | Skill | 829 |
| [ItsssssJack/power-design](https://github.com/ItsssssJack/power-design) | Claude Code skill that applies a brand system and fixed design rules to write a self-contained HTML slide deck or a responsive website. | HTML-first | Source editable | Skill | 856 |
| [sunbigfly/ppt-agent-skills](https://github.com/sunbigfly/ppt-agent-skills) | Code-driven presentation generation framework that treats deck creation like building software. | HTML-first, Image-based, Automation | Partially editable | Skill | 939 |
| [stackblitz/bolt-slides](https://github.com/stackblitz/bolt-slides) | React presentation framework with a bundled agent skill for producing interactive, responsive web decks. | HTML-first, React, Interactive | Source editable | Skill | 1,196 |
| [forguse/ref-to-pptx-skill](https://github.com/forguse/ref-to-pptx-skill) | Agent skill that lays out a reference deck plus source content as an HTML/SVG preview, then exports an editable PPTX through PPT Master 6.9.0 or later; licensed under MIT. | HTML-first, PPTX-native, Conversion | Editable | Skill | 1,150 |
| [minorun365/minorun-marp-skill](https://github.com/minorun365/minorun-marp-skill) | Claude Code skill for Japanese Marp talk decks that applies story, figure, and dark-theme rules, then exports and checks the deck through Marp CLI. | HTML-first, Markdown, QA | Source editable | Skill | 441 |
| [thePlannerIvan/planners-ppt-hell](https://github.com/thePlannerIvan/planners-ppt-hell) | Planner skill that draws each slide as SVG, reviews it on a web workbench, and converts the geometry into native editable PowerPoint with python-pptx; licensed under AGPL-3.0. | HTML-first, PPTX-native, Conversion, Template | Editable | Skill | 251 |
| [cclank/lanshu-html-ppt-templates](https://github.com/cclank/lanshu-html-ppt-templates) | Agent skill and 30 self-contained HTML presentation templates for business, academic, and interactive decks; new skill code is MIT, supplied original templates are not relicensed, and GitHub reports NOASSERTION. | HTML-first, Template | Source editable | Skill | 233 |
| [mujingquan835/Dawang-ppt](https://github.com/mujingquan835/Dawang-ppt) | Chinese presentation layout skill that turns documents, spreadsheets, and photos into a single-file offline editable HTML workbench, with optional native PPTX export through PptxGenJS; licensed under AGPL-3.0. | HTML-first, Editor, Conversion, PPTX-native | Editable | Skill | 195 |
| [code-on-sunday/slide-deck-generator](https://github.com/code-on-sunday/slide-deck-generator) | AI skill for generating interactive browser-based slide decks as React and Vite applications. | HTML-first, React, Interactive, Template | Source editable | Skill | 153 |
| [Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill) | Claude Code skill that designs slides as HTML, converts them to SVG, and packages the result as editable PPTX. | HTML-first, Conversion, Template, PPTX-native | Editable | Skill | 283 |
| [M1n-n9/academic-ppt-master](https://github.com/M1n-n9/academic-ppt-master) | Academic presentation skill that turns papers and documents into SVG-designed slide pages and editable PPTX decks. | HTML-first, PPTX-native, Academic, Conversion, Template | Editable | Skill | 389 |
| [Kuneosu/make-slide](https://github.com/Kuneosu/make-slide) | Universal AI skill for generating standalone HTML slide decks. | HTML-first, PDF, Template | Partially editable | Skill | 149 |
| [Krocean/PPHTML-BD](https://github.com/Krocean/PPHTML-BD) | Claude Code plugin that embeds live web pages in a PowerPoint slide show as a .pptm, and can redraw the same page as a macro-free editable .pptx; licensed under MIT. | HTML-first, Plugin, Conversion | Partially editable | Skill | 227 |
| [pamelafox/presentation-skills](https://github.com/pamelafox/presentation-skills) | Presentation skill collection for teachers and speakers that creates Reveal.js HTML decks and converts, reviews, outlines, and writes up existing slides; licensed under MIT. | HTML-first, Reveal.js, Conversion, QA | Source editable | Skill | 138 |
| [gongnyang/awesome-html-scrolline-deck](https://github.com/gongnyang/awesome-html-scrolline-deck) | Claude Code skill and engine for scroll-driven HTML decks on one continuous GSAP timeline, with six concept packs and optional MP4 export; licensed under MIT. | HTML-first, Animation, Video | Source editable | Skill | 132 |
| [romanticamaj/cinematic-deck](https://github.com/romanticamaj/cinematic-deck) | Claude Code and Codex skill plus engine that turns an outline into a single-file offline HTML presentation with real-time Three.js 3D scenes; licensed under MIT. | HTML-first, Animation, Interactive | Source editable | Skill | 125 |
| [KehanLiu/anim-slides](https://github.com/KehanLiu/anim-slides) | Coding-agent skill that turns static HTML slides or documents into interactive animated standalone SVG figures and HTML presentations; licensed under MIT. | HTML-first, Animation, QA | Source editable | Skill | 105 |
| [LearnPrompt/carl-3d-ppt](https://github.com/LearnPrompt/carl-3d-ppt) | Agent skill for Claude Code, Codex, and Cursor that builds a 100% offline single-file 3D HTML deck with Three.js and an optional Blender asset workflow; licensed under MIT. | HTML-first, Animation, Interactive | Source editable | Skill | 119 |
| [UniUni2000/slideblocks-skill](https://github.com/UniUni2000/slideblocks-skill) | Agent skill that creates and improves Slidev presentations from mixed source materials and ships a self-contained offline HTML file; licensed under MIT. | HTML-first, Markdown, PDF, QA | Source editable | Skill | 98 |
| [AIPMAndy/LivePPT](https://github.com/AIPMAndy/LivePPT) | Claude Code skill that turns Markdown or a README into a shareable single-file HTML presentation with paging, themes, and keyboard controls; licensed under MIT. | HTML-first, Markdown, Template | Source editable | Skill | 83 |
| [eduardo-de-bastiani/slideshow-skill](https://github.com/eduardo-de-bastiani/slideshow-skill) | Agent skill for building and revising self-contained offline HTML slide decks with clicker navigation and targeted edits; licensed under MIT. | HTML-first, Animation | Source editable | Skill | 77 |
| [arifszn/slide-wright](https://github.com/arifszn/slide-wright) | Claude Code, Codex, and Cursor presentation skill that compares visual directions first, then builds a single-file HTML deck with PowerPoint and PDF export; licensed under MIT. | HTML-first, Reveal.js, Conversion, PDF | Partially editable | Skill | 75 |
| [ZhouXing-AI/zhouxing-ppt-skill](https://github.com/ZhouXing-AI/zhouxing-ppt-skill) | Agent skill with six Chinese and English themes that builds editable offline HTML presentations and PDF downloads; the Indigo Fabric theme can also export PPTX; licensed under MIT. | HTML-first, Template, PDF, Bilingual | Source editable | Skill | 73 |
| [kaisersong/slide-creator](https://github.com/kaisersong/slide-creator) | Claude Code and OpenClaw skill that plans a brief and generates zero-dependency HTML presentations, with optional PPTX or PNG export through a separate skill. No license file. | HTML-first, Template, Conversion | Source editable | Skill | 65 |
| [codesstar/next-slide](https://github.com/codesstar/next-slide) | Skill for generating zero-dependency HTML presentations with curated styles, bilingual support, and PPT content conversion. | HTML-first, Conversion, Bilingual | Source editable | Skill | 57 |
| [marp-team/marp-cli](https://github.com/marp-team/marp-cli) | Marp CLI for converting Markdown slide decks into HTML, PDF, images, and PowerPoint files. | HTML-first, Markdown, Conversion | Partially editable | No | 3,986 |
| [archlizheng/frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) | Editable HTML presentation skill for Codex and Claude Code with drag-resize editing, slide reordering, local save/export, and PPTX-to-web conversion. | HTML-first, Editor, Conversion, Skill | Source editable | Skill | 591 |
| [mucsbr/ppt-agent-workflow-san](https://github.com/mucsbr/ppt-agent-workflow-san) | Agent workflow that creates HTML/PNG slide previews and converts HTML slides into natively editable PowerPoint decks. | HTML-first, Conversion, Image-based, Automation | Editable | Skill | 661 |
| [MYZY-AI/dokie-ai-ppt](https://github.com/MYZY-AI/dokie-ai-ppt) | Agent skill for creating interactive HTML slides that can be edited in Dokie and exported as PDF, PPTX, or images. | HTML-first, Editor, Conversion, Skill | Partially editable | Skill | 72 |
| [LangChat/langchat-slides](https://github.com/LangChat/langchat-slides) | Vue-based AI slide generator with multi-page editing and export to PPT, PDF, PNG, SVG, JPG, and WebP. | HTML-first, App, Editor, Conversion | Partially editable | No | 219 |
| [LearnPrompt/humanize-ppt](https://github.com/LearnPrompt/humanize-ppt) | Agent skill for audience-state-driven presentation planning, downstream renderer coordination, speaker notes, and delivery-focused QA. | HTML-first, Automation, QA, PPTX-native | Partially editable | Skill | 1,025 |
| [NomaDamas/slides-grab](https://github.com/NomaDamas/slides-grab) | Agent-oriented HTML slide authoring harness with a browser editor, validation and design gates, image-native mode, and experimental PPTX export. | HTML-first, Editor, QA, Conversion, Image-based | Source editable | Skill | 1,248 |
| [arcsin1/oh-my-ppt](https://github.com/arcsin1/oh-my-ppt) | Local-first AI HTML presentation app with document and PPTX import, visual editing, templates, animation, and multi-format export. | HTML-first, App, Editor, Conversion, Video | Editable | No | 2,949 |
| [gainubi/note-slides](https://github.com/gainubi/note-slides) | Agent skill for turning long-form source material into source-anchored HTML note decks with planning and delivery checks. | HTML-first, Conversion, QA | Source editable | Skill | 247 |
| [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) | Coding-agent skill for Reveal.js presentations with browser text editing, overflow validation, screenshot review, and PDF export. | HTML-first, Reveal.js, Editor, QA, PDF | Source editable | Skill | 432 |
| [wengzige/html-deck-editor](https://github.com/wengzige/html-deck-editor) | HTML deck conversion and editing workspace with local browser processing, AI-assisted adaptation, and an MCP workflow for agent edits. | HTML-first, Editor, Conversion, MCP | Source editable | MCP | 178 |
| [daniel-style/magic-slide](https://github.com/daniel-style/magic-slide) | Agent skill for self-contained HTML presentations with Magic Move transitions, speaker notes, modular source files, and optional research and image generation. | HTML-first, Animation, Speaker notes, Research | Source editable | Skill | 170 |
| [sandeco/mira-animator](https://github.com/sandeco/mira-animator) | Multi-agent workflow for animated HTML decks and presentation videos; PolyForm Noncommercial permits monetized content but prohibits resale or embedding Mira in commercial software. | HTML-first, Animation, Video, Noncommercial | Source editable | Skill | 268 |
| [pipipi-pikachu/PPTist](https://github.com/pipipi-pikachu/PPTist) | Web slide editor with template-based AIPPT, an AI-oriented data schema, rich canvas editing, and PPTX import and export; licensed under AGPL-3.0 with separate commercial licensing available. | HTML-first, App, Editor, Conversion, PPTX-native | Editable | No | 9,571 |
| [TurkiHassan/nevermind-slides](https://github.com/TurkiHassan/nevermind-slides) | Agent skill that turns papers and complex topics into Arabic narrative 1920x1080 HTML presentations with morph motion, camera zoom, and bundled Arabic fonts; the LICENSE file is MIT plus third-party notices, and GitHub reports NOASSERTION. | HTML-first, Animation, Academic, QA | Source editable | Skill | 59 |
| [SlideSpeak/slide-design-skill](https://github.com/SlideSpeak/slide-design-skill) | Agent skill that derives a visual style from a brief and renders 1920x1080 HTML slides with charts, tables, and optional imagery; licensed under MIT. | HTML-first, Template | Source editable | Skill | 53 |
| [bisque-cloud/presenter](https://github.com/bisque-cloud/presenter) | Agent skill that writes an HTML slide deck, narrates it locally, and publishes a shareable watch URL; licensed under MIT. | HTML-first, Video | Source editable | Skill | 45 |
| [TurkiHassan/tile-worlds-deck](https://github.com/TurkiHassan/tile-worlds-deck) | Agent skill that builds one offline interactive 3D HTML presentation from a deck.json file, in Arabic or English; licensed under MIT. | HTML-first, Interactive, Bilingual | Source editable | Skill | 43 |
| [keanu77/htmlpptskill](https://github.com/keanu77/htmlpptskill) | Agent skill for offline reveal.js HTML decks with screenshot QA, QR checks, live polling, and handout or native PPTX export; licensed under MIT. | HTML-first, Reveal.js, QA, PDF, Conversion | Source editable | Skill | 37 |

## Image-First Presentation Workflows

Workflows centered on image models or whole-slide images, then packaging those slides as PPTX, PDF, video, or web presentations.

| Repository | Description | Tags | Editability | Skill | Stars |
| --- | --- | --- | --- | --- | --- |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) | AI-native Nano Banana Pro presentation app for generating slides from ideas, outlines, assets, or page descriptions, with editable PPT export. | Image-first, Image-based, App, PDF, Video | Partially editable | No | 16,301 |
| [op7418/NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | NanoBanana PPT skills for generating high-quality presentation images and videos with smart transitions and interactive playback. | Image-first, Image-based, Video | Image-based | Skill | 3,465 |
| [GordenSun/GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) | Codex skills that generate whole-slide image decks, then reconstruct them into layered PPTX files with picture backgrounds, frames, icons, and editable text; the repository has no LICENSE file, and its README allows commercial use with attribution. | Image-first, Image-based, Conversion | Partially editable | Skill | 2,433 |
| [helloianneo/ian-handdrawn-ppt](https://github.com/helloianneo/ian-handdrawn-ppt) | Codex skill for generating full-page Chinese hand-drawn technical presentation visuals as PNG images. | Image-first, Image-based | Image-based | Skill | 1,576 |
| [NyxTides/ppt-image-first](https://github.com/NyxTides/ppt-image-first) | Image-first PPT skill for Codex, Claude Code, and Opencode CLI workflows. | Image-first, Image-based | Image-based | Skill | 1,259 |
| [JuneYaooo/gpt-image2-ppt-skills](https://github.com/JuneYaooo/gpt-image2-ppt-skills) | Skill for cloning PPTX visual layouts with gpt-image-2 while replacing the content, including bundled styles. | Image-first, Image-based, Template | Image-based | Skill | 1,579 |
| [ningzimu/codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | Codex skill for generating image-based PowerPoint decks with gpt-image-2. | Image-first, Image-based | Image-based | Skill | 8,769 |
| [HKUDS/Paper2Slides](https://github.com/HKUDS/Paper2Slides) | Document-to-slide pipeline that uses RAG, planning, and image generation to render slide images and PDF decks. | Image-first, Image-based, Academic, PDF | Image-based | No | 3,893 |
| [Pikapika260214/rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt) | Codex skills that turn rough consulting inputs into PNG slides and image-only PPTX, with a separate per-slide converter for native text, shapes, and cropped images. | Image-first, Image-based, Conversion | Partially editable | Skill | 591 |
| [irenerachel/visual-style-ppt-skill](https://github.com/irenerachel/visual-style-ppt-skill) | Visual-style skill that generates one image per slide and packages those images into an image-only PPTX; the repository does not declare a license. | Image-first, Image-based | Image-based | Skill | 407 |
| [Ronnie2025/codex-ppt-skill](https://github.com/Ronnie2025/codex-ppt-skill) | Codex skill, separate from ningzimu/codex-ppt-skill, that generates whole-slide images for Chinese B2B decks and can split pages into editable PPTX elements or SVG. | Image-first, Image-based, Conversion | Image-based | Skill | 228 |
| [oil-oil/oil-slide](https://github.com/oil-oil/oil-slide) | Agent skill that generates whole-deck design images first, rebuilds each slide as editable HTML checked against those images, and can export native PPTX, including 3:4 Xiaohongshu carousels and a DeepSeek Harness plugin. | Image-first, Image-based, Conversion | Partially editable | Skill | 362 |
| [grapeot/nbp_slides](https://github.com/grapeot/nbp_slides) | AI-generated slide deck generator with narrative-based methodology and templates. | Image-first, Image-based, HTML-first, PPTX | Image-based | No | 91 |
| [stevenjinlong/awesome-ppt-skills](https://github.com/stevenjinlong/awesome-ppt-skills) | Codex skills for image-first PPT generation with gpt-image-2 and editable reconstruction handoff. | Image-first, Image-based | Partially editable | Skill | 76 |
| [snowmanzhuang/yixueAIganhuo-PPT](https://github.com/snowmanzhuang/yixueAIganhuo-PPT) | Medical academic PPT workflow based on gpt-image-2 and PaddleOCR for generating slide decks from papers, PDFs, figures, screenshots, and prepared materials, then rebuilding editable PPTX files. | Image-first, Image-based, Academic, Conversion, PDF | Partially editable | Skill | 204 |
| [nexu-io/codex-slides](https://github.com/nexu-io/codex-slides) | Image-native Codex slide studio with persistent projects, research, parallel rendering, editing, and export; bundled community previews retain upstream attribution terms. | Image-first, Image-based, App, Codex, MCP | Image-based | MCP | 1,025 |
| [zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills) | Academic paper skills for Codex and Claude Code: paper-deck plans a deck brief and slide outline from a paper or arXiv link, generates styled 16:9 slide images, and exports PPTX/PDF; also includes paper figures and HTML deep-dive articles. No license file. | Image-first, Image-based, Academic, PDF | Image-based | Skill | 1,943 |
| [qybaihe/codex-ppt](https://github.com/qybaihe/codex-ppt) | Codex skill, separate from ningzimu/codex-ppt-skill, that generates 16:9 whole-slide images by default and compiles a PDF, with an optional multi-layer editable PPTX rebuild; licensed under MIT. | Image-first, Image-based, PDF, Conversion, QA | Partially editable | Skill | 61 |

## PPTX-Native Generation Workflows

Workflows that directly generate native editable PPTX files through PptxGenJS, python-pptx, Office XML, or PowerPoint APIs.

| Repository | Description | Tags | Editability | Skill | Stars |
| --- | --- | --- | --- | --- | --- |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | AI-driven workflow for producing natively editable PowerPoint decks from documents, URLs, and Markdown. | PPTX-native, Template | Editable | Skill | 88,048 |
| [crazyykhllc-bit/CyberPPT](https://github.com/crazyykhllc-bit/CyberPPT) | Codex skill that locks consulting-slide composition with ImageGen blueprints, then rebuilds each page in PptxGenJS as native text, shapes, tables, and charts, admitting cropped images only for complex visuals. | PPTX-native, Conversion | Partially editable | Skill | 2,009 |
| [veasion/AiPPT](https://github.com/veasion/AiPPT) | AI PPT generator from topics, files, or URLs, with template customization and support for charts, animations, and 3D effects. | Automation, Conversion, App, PPTX-native | Editable | No | 1,932 |
| [brianlee0113/hire-your-mck](https://github.com/brianlee0113/hire-your-mck) | Claude, Codex, and Cursor skill that turns a brief into a JSON storyline, then renders native editable PowerPoint charts and text with python-pptx plus a per-slide Excel source workbook; licensed under MIT. | PPTX-native, Template, QA | Editable | Skill | 2,708 |
| [SmartSchoolAI/ai-to-pptx](https://github.com/SmartSchoolAI/ai-to-pptx) | Open-source AI assistant for generating PPTX outlines and decks with template selection, online editing, and export. | PPTX-native, App, Template | Editable | No | 1,467 |
| [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | Claude skill for academic presentations, enforcing action titles, argument structure, exhibit discipline, citations, and communication-first design. | PPTX-native, Template | Editable | Skill | 1,980 |
| [sunchaokun/PPT-Design-Skill](https://github.com/sunchaokun/PPT-Design-Skill) | Design skill for OpenCode, Claude Code, and Codex that builds native editable PowerPoint with pptx-designer, then reviews rendered pages. | PPTX-native, Template | Editable | Skill | 572 |
| [zhouwei713/luobo-ppt](https://github.com/zhouwei713/luobo-ppt) | Agent skill that uses python-pptx to generate a new deck or restyle an existing PPTX into native editable PowerPoint. | PPTX-native, Template | Editable | Skill | 579 |
| [barun-saha/slide-deck-ai](https://github.com/barun-saha/slide-deck-ai) | AI-assisted PowerPoint deck generation. | PPTX-native, App, Backend, PDF | Editable | No | 382 |
| [addsumtech/slides_maker](https://github.com/addsumtech/slides_maker) | Agent skill that turns papers, repositories, and documents into native editable PPTX with notes, charts, and automated review. | PPTX-native, Template, Automation, QA | Editable | Skill | 782 |
| [HuiMi24/chatppt](https://github.com/HuiMi24/chatppt) | ChatGPT/Ollama-powered tool for generating PPT or slides, with English and Chinese output support. | PPTX-native, App, Backend | Editable | No | 306 |
| [acnlie/open-kimi-ppt-skill](https://github.com/acnlie/open-kimi-ppt-skill) | Unofficial Kimi Slides skill that writes editable PPTD projects and exports native PPTX with a local browser editor; the repository limits use to learning and research. | PPTX-native, Editor | Editable | Skill | 283 |
| [hustcer/pptx-nova](https://github.com/hustcer/pptx-nova) | Agent skill that creates, edits, refurbishes, translates, and checks slides as native editable PPTX through the xdoc runtime. | PPTX-native, Automation, QA | Editable | Skill | 382 |
| [Rimagination/easyslides](https://github.com/Rimagination/easyslides) | Academic skill that turns a paper PDF into an editable PowerPoint deck while keeping original figures and citations; the default route writes native DrawingML objects, with an optional whole-slide image rebuild; licensed under MIT. | PPTX-native, Academic, Template, QA | Partially editable | Skill | 267 |
| [CyberTimon/Powerpointer](https://github.com/CyberTimon/Powerpointer) | GPT-powered PowerPoint generator using Python and python-pptx. | PPTX-native, App, Backend | Editable | No | 182 |
| [likaku/Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | Consulting-style PowerPoint design system for AI agents, with many layout patterns and python-pptx output. | PPTX-native, Template, Automation | Editable | Skill | 387 |
| [dminghao12-dotcom/bluewhite-ppt-skills](https://github.com/dminghao12-dotcom/bluewhite-ppt-skills) | Four blue-white skills for journal-club paper reviews, academic defenses, innovation-project defenses, and work reports. PptxGenJS, python-pptx, and Office XML write native editable PPTX; licensed under MIT. | PPTX-native, Template | Editable | Skill | 326 |
| [Noi1r/powerpoint-skill](https://github.com/Noi1r/powerpoint-skill) | PowerPoint skill for academic slides, formulas, and diagrams using PptxGenJS. | PPTX-native, PDF, Automation | Editable | Skill | 138 |
| [siril9/presentation-skill](https://github.com/siril9/presentation-skill) | Coding-agent skill and Codex plugin that rebuilds outline.json into a native editable PowerPoint deck with PptxGenJS, then runs layout and visual QA; licensed under MIT. | PPTX-native, Template, QA | Editable | Skill | 120 |
| [li-2132/zhuzhu-ppt-skill](https://github.com/li-2132/zhuzhu-ppt-skill) | Academic group-meeting skill for Claude Code and Codex that builds white-background native PowerPoint decks with python-pptx, speaker notes, cropped paper figures, and preview checks; licensed under MIT. | PPTX-native, Academic, QA | Partially editable | Skill | 144 |
| [123zhaozheng/SlideForge](https://github.com/123zhaozheng/SlideForge) | Agent skill that generates icons and illustrations with an image model, extracts them as transparent assets, and composes those assets with native OOXML vector shapes and text into an editable PPTX; licensed under MIT. | PPTX-native, Image-based | Partially editable | Skill | 101 |
| [ACTAshui/sjtu-ppt-template-skill](https://github.com/ACTAshui/sjtu-ppt-template-skill) | Codex skill for editable Shanghai Jiao Tong University style PowerPoint decks with native text, charts, and diagrams. No license file. | PPTX-native, Academic, Template, QA | Partially editable | Skill | 92 |
| [hemu996/smart-ppt-designer](https://github.com/hemu996/smart-ppt-designer) | Agent skill that retrieves visual styles from source material and builds native editable PPTX with PptxGenJS, then runs layout checks and a self-score; licensed under MIT. | PPTX-native, Template, QA | Partially editable | Skill | 81 |
| [appautomaton/presentation](https://github.com/appautomaton/presentation) | Skill bundle for Claude Code and Codex that builds editable consulting-style PowerPoint decks with PptxGenJS, plus a separate HTML-to-PDF deck skill; licensed under MIT. | PPTX-native, Template, PDF | Editable | Skill | 77 |
| [AIPMAndy/PPTskill](https://github.com/AIPMAndy/PPTskill) | Skill based on ppt-master that converts PDF, DOCX, URLs, or Markdown into SVG pages and exports native editable PPTX with DrawingML shapes and text; licensed under MIT. | PPTX-native, Template, Conversion | Editable | Skill | 65 |
| [tristan-mcinnis/pptx-from-layouts-skill](https://github.com/tristan-mcinnis/pptx-from-layouts-skill) | Claude Code skill for generating PowerPoint decks from Markdown using template slide master layouts. | PPTX-native, Template, Automation | Editable | Skill | 45 |
| [OMSociety/dsh-ppt-maker](https://github.com/OMSociety/dsh-ppt-maker) | DeepSeek Harness plugin and skill that creates, edits, checks, and exports editable PPTX from a PPTD project; the LICENSE file is MIT-NA, and GitHub reports NOASSERTION. | PPTX-native, Plugin, QA, PDF | Partially editable | Skill | 40 |
| [CoraEJones/research_ppt_skill](https://github.com/CoraEJones/research_ppt_skill) | Skill for research group-meeting PowerPoint decks that keeps formulas, charts, and connectors as native editable objects. No license file. | PPTX-native, Academic, QA | Editable | Skill | 37 |
| [LameGz/MemoPPT](https://github.com/LameGz/MemoPPT) | Hermes skill that authors HTML and SVG slides, then compiles them with python-pptx into native editable PPTX; licensed under MIT. | PPTX-native, Template, QA | Partially editable | Skill | 33 |
| [liustack/pptwise](https://github.com/liustack/pptwise) | Agent skill and DeepSeek Harness plugin that renders native editable PPTX locally with PptxGenJS; chart bars are editable shapes rather than native chart objects; licensed under MIT. | PPTX-native, Plugin, Template | Partially editable | Skill | 33 |
| [lalalalulu2/uni-slides](https://github.com/lalalalulu2/uni-slides) | Agent skill that fills real university or workplace templates and defaults to editable PPTX, with optional Marp HTML or LaTeX Beamer; the LICENSE file is MIT plus a trademark notice, and GitHub reports NOASSERTION. | PPTX-native, Academic, Template | Editable | Skill | 32 |
| [PHY041/claude-skill-academic-ppt](https://github.com/PHY041/claude-skill-academic-ppt) | Claude Code skill for academic defense presentations from LaTeX or PDF, with figures, notes, and Q&A prediction. | PPTX-native, PDF, Template | Partially editable | Skill | 32 |
| [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) | Agentic framework for reflective PowerPoint generation with PPTX export, offline mode, WebUI, CLI, and MCP support. | PPTX-native, Agent, MCP, Research | Editable | MCP | 5,359 |
| [GordenSun/GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) | Python-pptx skill for building editable PowerPoint decks by applying structured text edits to bundled templates; the templates are limited to personal, research, and non-commercial educational use. | PPTX-native, Template, Automation | Editable | Skill | 4,746 |
| [YOOTeam/OpenPPT](https://github.com/YOOTeam/OpenPPT) | Open-source AI PPT editor covering generation, import, online editing, presentation playback, and Office-compatible PPTX export. | PPTX-native, App, Editor, Template | Editable | No | 1,103 |
| [OpenDCAI/Paper2Any](https://github.com/OpenDCAI/Paper2Any) | Research-paper multimodal workflow for editable figures, diagrams, posters, and slide decks, including Paper2PPT, PDF2PPT, and Image2PPT. | PPTX-native, Academic, Conversion, Image-based | Editable | No | 2,833 |
| [zouchenzhen/thesis-defense-pptx-skill](https://github.com/zouchenzhen/thesis-defense-pptx-skill) | Claude Code skill for generating editable thesis-defense PowerPoint decks from LaTeX or PDF papers and PPTX templates. | PPTX-native, Academic, Template, PDF | Editable | Skill | 296 |
| [Sven-LI-sankyuu/presentation-skills](https://github.com/Sven-LI-sankyuu/presentation-skills) | Presentation skill collection centered on polished, editable, and validated PowerPoint deck generation workflows. | PPTX-native, Template, Automation, QA | Editable | Skill | 183 |
| [jitOffice/aippt](https://github.com/jitOffice/aippt) | Vue AI presentation editor with multi-model generation, canvas editing, and PPTX export through PptxGenJS. | PPTX-native, App, Editor, Template | Editable | No | 75 |
| [MartinPacker/md2pptx](https://github.com/MartinPacker/md2pptx) | Markdown-to-PowerPoint converter built on python-pptx with template support. | PPTX-native, Markdown, Template, CLI | Editable | No | 517 |
| [bowenliang123/markdown-exporter](https://github.com/bowenliang123/markdown-exporter) | Agent skill, Dify plugin, and CLI for exporting Markdown to PPTX, DOCX, HTML, PDF, and other formats with template support. | PPTX-native, Markdown, Conversion, Template | Editable | Skill | 278 |

## PPTX Libraries and Automation Infrastructure

Underlying PPTX libraries, MCP servers, Office automation, backend services, and editable reconstruction or conversion infrastructure.

| Repository | Description | Tags | Editability | Skill | Stars |
| --- | --- | --- | --- | --- | --- |
| [gitbrent/PptxGenJS](https://github.com/gitbrent/PptxGenJS) | JavaScript library for creating PowerPoint presentations. | Library, PPTX-native, Automation | Editable | No | 6,531 |
| [open-xml-templating/docxtemplater](https://github.com/open-xml-templating/docxtemplater) | Template engine for generating DOCX and PPTX with placeholders, loops, and conditions; advanced PowerPoint modules are commercial. | Library, Template, Automation, PPTX-native | Editable | No | 3,663 |
| [scanny/python-pptx](https://github.com/scanny/python-pptx) | Python library for creating and updating PowerPoint files. | Library, PPTX-native, Automation | Editable | No | 3,627 |
| [fatdog-pro/image-ppt](https://github.com/fatdog-pro/image-ppt) | Skill shipped as README.md and image-ppt.zip that redraws an uploaded scientific diagram as native editable objects in PowerPoint, WPS, or Illustrator. The repository root has no license file; the zip contains an MIT license. | Conversion, Image-based, Automation | Editable | Skill | 469 |
| [singerla/pptx-automizer](https://github.com/singerla/pptx-automizer) | Node.js library for modifying, merging, and templating PowerPoint files. | Library, Automation, PPTX-native, Template | Editable | No | 256 |
| [Arinin77/image2editable-ppt](https://github.com/Arinin77/image2editable-ppt) | Codex skill that rebuilds diagrams, screenshots, and paper figures into editable PowerPoint with native text, shapes, and connectors. | Conversion, Image-based, PPTX-native | Editable | Skill | 192 |
| [wyozi/react-pptx](https://github.com/wyozi/react-pptx) | React wrapper for PptxGenJS that creates PowerPoint presentations from declarative JSX components in Node.js or the browser. | Library, React, PPTX-native | Editable | No | 216 |
| [EveryInc/hands-on-deck](https://github.com/EveryInc/hands-on-deck) | Agent-oriented CLI and skill for inspecting, patching, creating, rendering, linting, and verifying PowerPoint files. | CLI, Automation, PPTX-native, QA | Editable | Skill | 228 |
| [atharva9167j/dom-to-pptx](https://github.com/atharva9167j/dom-to-pptx) | Client-side DOM/CSS to editable PowerPoint converter with an agent skill installer. | HTML-first, Conversion, Library, PPTX-native | Editable | Skill | 407 |
| [JuniverseCoder/MinerU2PPT](https://github.com/JuniverseCoder/MinerU2PPT) | Converts PDFs and images into editable PowerPoint presentations using structure extraction. | Conversion, PPTX-native, PDF, Image-based | Editable | No | 198 |
| [xiao24bei/xiaobei-skill-image-to-vba](https://github.com/xiao24bei/xiaobei-skill-image-to-vba) | Agent skill for reconstructing academic figures and slide screenshots as editable Office shapes and VBA code. | Conversion, Image-based, VBA, PowerPoint, Automation | Editable | Skill | 681 |
| [frederick-kk/ppt-rebuilder-king](https://github.com/frederick-kk/ppt-rebuilder-king) | ChatGPT project package that rebuilds a single-page screenshot into an editable PPTX, using native objects for body text and basic shapes and cropped images for complex word art and icons; first-party code is MIT. | Conversion, Image-based | Partially editable | No | 153 |
| [SlideSpeak/slidespeak-backend](https://github.com/SlideSpeak/slidespeak-backend) | Backend for SlideSpeak, supporting AI summaries, Q&A, and PowerPoint creation workflows. | Backend, Automation, Conversion, PPTX-native, PDF | Unknown | No | 95 |
| [CodingFeng101/slide-alchemy](https://github.com/CodingFeng101/slide-alchemy) | Codex and Claude Code skill that rebuilds image-based PPTX files, screenshots, and scanned slides as editable PowerPoint with native text, shapes, and regenerated or cropped images; licensed under MIT. | Conversion, Image-based, PPTX-native, OCR | Partially editable | Skill | 80 |
| [jiang-zl/lotraAI-image2slide-skill](https://github.com/jiang-zl/lotraAI-image2slide-skill) | Codex skill that reconstructs scientific figures as layered editable PowerPoint slides with native text, shapes, connectors, and Office Math. No license file. | Conversion, Image-based, Academic | Partially editable | Skill | 46 |
| [trsdn/mcp-server-ppt](https://github.com/trsdn/mcp-server-ppt) | MCP server and CLI for creating, editing, and exporting PowerPoint through the Windows PowerPoint COM API. | MCP, Automation, PowerPoint, COM | Editable | MCP | 44 |
| [ningzimu/image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | Codex skill for converting slide images, PDFs, and image-based PPTX files into editable PowerPoint decks. | Conversion, Image-based, PDF | Editable | Skill | 3,822 |
| [PHPOffice/PHPPresentation](https://github.com/PHPOffice/PHPPresentation) | LGPL-3.0 PHP library for creating and writing PowerPoint and OpenDocument presentation files. | Library, PPTX-native, Automation | Editable | No | 1,368 |
| [ykuwai/ppt-mcp](https://github.com/ykuwai/ppt-mcp) | PowerPoint MCP server for real-time PowerPoint control through COM automation. | MCP, Automation, PowerPoint | Editable | MCP | 167 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | Local-first Office CLI for AI agents to create, inspect, edit, render, and automate PowerPoint files without Microsoft Office. | CLI, Automation, PPTX-native, Preview | Editable | Skill | 34,437 |
| [laihenyi/NBLM2PPTX](https://github.com/laihenyi/NBLM2PPTX) | Converts NotebookLM PDF slide exports into PPTX with slide backgrounds and editable text layers. | Conversion, PDF, Image-based, PPTX-native | Partially editable | No | 356 |
| [soulmujoco/EditableImage2PPTSkill](https://github.com/soulmujoco/EditableImage2PPTSkill) | Codex skill for reconstructing slide screenshots or exported slide images into editable PowerPoint decks with editable text, native shapes, extracted assets, and QA helpers. | Conversion, Image-based, PPTX-native, Automation | Editable | Skill | 81 |
| [Morgensonne/EditDeck](https://github.com/Morgensonne/EditDeck) | End-to-end deck workflow that creates slide images, standard PPTX files, and fully editable PPTX decks, including reconstruction from existing slide images. | Conversion, Image-based, PPTX-native, Automation | Editable | No | 1,195 |
| [Tansuo2021/OCRPDF-TO-PPT](https://github.com/Tansuo2021/OCRPDF-TO-PPT) | Converts images and PDF pages into editable PowerPoint decks by placing OCR text boxes over slide backgrounds. | Conversion, PDF, OCR, PPTX-native | Partially editable | No | 472 |
| [ShapeCrawler/ShapeCrawler](https://github.com/ShapeCrawler/ShapeCrawler) | .NET library for reading, creating, and modifying PowerPoint files through an API built on Open XML SDK. | Library, PPTX-native, Automation, .NET | Editable | No | 450 |
| [Daniel-Siae/image2pptx](https://github.com/Daniel-Siae/image2pptx) | Uses PaddleOCR-VL to parse document images into structured OCR data and rebuild editable PPTX slides with text boxes, tables, and image blocks. | Conversion, Image-based, OCR, PPTX-native | Editable | No | 26 |
| [JadeLiu-tech/px-image2pptx](https://github.com/JadeLiu-tech/px-image2pptx) | Converts static slide images into editable PPTX text layers using OCR, text masking, inpainting, and python-pptx reconstruction. | Conversion, Image-based, OCR, PPTX-native | Partially editable | No | 41 |
| [yingkitw/ppt-rs](https://github.com/yingkitw/ppt-rs) | Rust PPTX library and CLI for Markdown-to-PPTX, HTML-to-PPTX, PPTX-to-HTML, image export, and MCP workflows. | Library, PPTX-native, Conversion, MCP | Editable | MCP | 55 |
| [abdelkrimkr/html2pptx](https://github.com/abdelkrimkr/html2pptx) | Node.js CLI and library for converting HTML files into PowerPoint by mapping text, images, SVG, and CSS layout into PPTX objects. | HTML-first, Conversion, PPTX-native, Library | Editable | No | 25 |
| [supercurses/powerpoint](https://github.com/supercurses/powerpoint) | PowerPoint-focused MCP server for creating presentations with python-pptx, serving as an early baseline in the PPT MCP ecosystem. | MCP, Automation, PPTX-native, PowerPoint | Editable | MCP | 145 |
| [Ayushmaniar/powerpoint-mcp](https://github.com/Ayushmaniar/powerpoint-mcp) | Windows PowerPoint MCP server using pywin32 and COM automation for local PowerPoint control. | MCP, Automation, PowerPoint, COM | Editable | MCP | 135 |
| [daekeun-ml/ppt-translator](https://github.com/daekeun-ml/ppt-translator) | PowerPoint translation CLI and MCP server that preserves layout and structure while translating PPTX content with Amazon Bedrock. | MCP, Translation, Automation, PPTX-native | Editable | MCP | 73 |
| [theWDY/office-editor-mcp](https://github.com/theWDY/office-editor-mcp) | Office document MCP server with explicit PowerPoint creation and editing support alongside Word and Excel workflows. | MCP, Automation, PowerPoint, Office | Editable | MCP | 93 |
| [ferdinandobons/brand-docs](https://github.com/ferdinandobons/brand-docs) | Office template automation skills that extract reusable brand profiles and generate same-format PowerPoint, Word, and Excel files with deterministic and visual QA. | Template, Automation, PPTX-native, QA, Office | Editable | Skill | 319 |
| [ZhiweiWei-NAMI/PPT-Visual-Replica](https://github.com/ZhiweiWei-NAMI/PPT-Visual-Replica) | Image-to-editable-PowerPoint reconstruction skill with semantic asset decomposition, native text and connectors, residual tracking, and fail-closed delivery validation. | Conversion, Image-based, PPTX-native, QA | Editable | Skill | 136 |
| [solider-shuwen/shuttleslide](https://github.com/solider-shuwen/shuttleslide) | Python library and CLI for bidirectional PowerPoint-to-HTML conversion with round-trip metadata, editable DrawingML output, and optional AI generation and review. | Library, Conversion, HTML-first, PPTX-native, Automation | Editable | Skill | 160 |
| [icebird1998/scientific-illustrator](https://github.com/icebird1998/scientific-illustrator) | Codex plugin for reconstructing scientific reference images as editable PowerPoint, WPS, or draw.io objects with staged drawing, inspection, and correction. | Plugin, MCP, Automation, PowerPoint, Conversion, QA | Editable | MCP | 1,081 |
| [m3dev/pptx-template](https://github.com/m3dev/pptx-template) | Python template engine and CLI for filling PowerPoint templates from JSON, CSV, Excel, or Python model data. | Library, Template, Automation, PPTX-native, CLI | Editable | No | 119 |
| [pipipi-pikachu/pptxtojson](https://github.com/pipipi-pikachu/pptxtojson) | Browser-first PPTX parser that converts slides, elements, assets, themes, and speaker notes into structured JSON for editing and AI document workflows. | Library, Conversion, PPTX, Parser | Unknown | No | 460 |
| [ssine/pptx2md](https://github.com/ssine/pptx2md) | PowerPoint-to-Markdown converter that preserves hierarchy, lists, formatting, images, tables, and speaker notes for content and agent workflows. | Conversion, Markdown, PPTX, Parser | Unknown | No | 1,286 |

## Scope

Included projects should have a direct relationship to AI-assisted presentation work: generating slides, editing PPTX files, converting content into presentations, reconstructing editable decks, or rendering and validating slides.

Categories are based on the source representation of the main workflow, not the final export format. PPTX export does not automatically make a project PPTX-native; `Skill`, `editable PPTX`, and `PPTX export` are tags, not category decisions.

GitHub repositories should have at least 25 stars before being included.

If a project is only a subdirectory or skill inside a broad collection, general agent framework, or multi-skill repository, and the parent repository's stars do not represent that PPT workflow itself, it should not be included in the main list.

Out of scope:

- Generic AI writing tools without a presentation workflow.
- Generic image generators without slide or deck output.
- Generic slide frameworks without AI, agent, or PowerPoint automation behavior.
- Template marketplaces with no open repository or technical workflow.
- Archived, deprecated, or empty repositories.

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before suggesting a project. If you find an issue with a category, description, or link, please [open an issue](https://github.com/ningzimu/awesome-ai-ppt/issues).

## Contributors

Thanks to everyone who has helped maintain and improve this project.

<a href="https://github.com/ningzimu/awesome-ai-ppt/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ningzimu/awesome-ai-ppt" alt="Contributors">
</a>
