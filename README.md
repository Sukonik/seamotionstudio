<div align="center">

# 🌊 SeaMotionStudio 🎬

### From imagination to motion.

**An open-source, agent-friendly development studio for animation, video and visual experiences.**

Create with ChatGPT, Claude, Codex and other AI agents — from a single concept to an editable scene, a cinematic loop and a verified video export.

[![License: MPL 2.0](https://img.shields.io/badge/license-MPL--2.0-00A6A6?style=for-the-badge)](LICENSE)
[![Stage: Foundation](https://img.shields.io/badge/stage-foundation-12334C?style=for-the-badge)](docs/WEBSITE-ROADMAP.md)
[![Agent workflow](https://img.shields.io/badge/AI-agent%20workflow-1976A3?style=for-the-badge)](AGENTS.md)

[📚 Agent Guide](AGENTS.md) · [🎬 Studio Skill](skills/seamotionstudio/SKILL.md) · [🗺 Website Roadmap](docs/WEBSITE-ROADMAP.md) · [🧪 Example Brief](examples/cinematic-canvas.json) · [💬 Issues](https://github.com/Sukonik/seamotionstudio/issues)

</div>

---

## 🌊 What is SeaMotionStudio?

SeaMotionStudio is a modular project for creators and agents who want to **develop real motion, not just animate a static poster**. It connects creative direction, programmatic animation, physical 3D motion, video editing and practical export verification into a reusable workflow. It is designed for artists, developers, musicians and creators who may not have a conventional animation or video editing background.

The initial inspiration came from making cinematic Spotify Canvases for NAKO GOLD: a single artwork, a seven-second loop, correctly moving wheels and road, storm light, authentic rain contact and several iterations until the direction felt right.

> **Current status:** Repository foundation, portable agent playbook, example project brief and website roadmap. The interactive website and rendering adapters are planned. No live hosted render service is claimed.

## 🎞 What we want creators to make

| Creative project | Planned production use |
|---|---|
| 🎵 Spotify Canvases | Short, silent, seamless portrait loops |
| 🌃 Cinematic animations | Camera tracking, noir/anime-inspired atmosphere, dynamic lighting |
| 🎧 Music visualizers | Original or authorized artwork and visual motion |
| 📱 Short-form video | Reels, TikTok and YouTube Shorts |
| 📺 Landscape video | YouTube, intros, explainer videos, trailers and promos |
| 🖥 Website motion | Lightweight hero videos, animated branding, product demos |
| ✨ Motion graphics | Titles, text, graphics, particles, transitions and overlays |
| 🧊 3D scenes | Physical motion, camera paths, previsualization and rendered scenes |

Each project should have an editable brief, feasible renderer, draft, versioned final video and technical QA report. A platform-sized derivative and optional high-resolution master are separate artifacts.

## 🧰 The upstream skill ecosystem

SeaMotionStudio is being designed to **work alongside**, not replace, the following open-source and agent-oriented projects. We reference their relevant methods and docs; these are not yet bundled or fully integrated.

| GitHub project | Why it matters |
|---|---|
| [iArt — Motion Skills](https://github.com/iart-ai/motion-skills) | Art direction, animation principles, motion language, and programmatic video |
| [Remotion — Official Agent Skills](https://github.com/remotion-dev/skills) | Frame-based React compositions, media markup, Studio preview and rendering |
| [Agent Video Editing Skills](https://github.com/iamaanahmad/agents-video-editing-skills) | FFmpeg, Blender, renderer selection, editing, platform exports and video QA |
| [vargHQ — Skills](https://github.com/vargHQ/skills) | Shot previsualization, film production planning, media review and finishing |
| [HeyGen — HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS/JavaScript compositions and deterministic video rendering |

Other proposed production tools include Blender, Three.js and FFmpeg/ffprobe. Installation, capability checks, independent licenses and API requirements apply to each engine. Paid image-to-video services and cloud rendering will be optional, explicit choices—not hidden dependencies.

### Our own portable skill

[SeaMotionStudio SKILL.md](skills/seamotionstudio/SKILL.md) is an original, general-purpose agent playbook informed by these projects and our practical animation testing. It covers platform briefs, choosing a renderer, physical motion, previewing, seam continuity, exports and QA. It can be read directly or installed through the user's supported agent skill workflow. No online provider or account is required to read it.

## 🤖 How agents and creators will work together

```mermaid
flowchart LR
    A["Artwork or footage"] --> B["Project brief / manifest"]
    B --> C["ChatGPT · Claude · other agents"]
    C --> D["Choose feasible renderer"]
    D --> E["Preview & creative review"]
    E --> F["Render master"]
    F --> G["Export for platform"]
    G --> H["Verify MP4 & loop"]
    E -. "Revise" .-> B
```

1. Start with artwork, footage or a visual concept you own or are authorized to use.
2. Choose a platform, framing, duration and motion direction.
3. Create a portable project brief that an agent can understand.
4. Ask that agent to select a feasible rendering approach and produce a draft.
5. Review the movement and refine only what needs changing.
6. Export the finished video, master when appropriate, and a QA summary.

The studio won't magically give an agent tools it lacks. A ChatGPT or Claude session needs the required source files, execution environment or authorized tools, and any needed account or credentials. The local-first route is meant to keep that setup transparent.

### Try the workflow today

The website is not built yet, but the instructions and sample brief are ready.

- [Read the agent guide](AGENTS.md)
- [Open the portable skill](skills/seamotionstudio/SKILL.md)
- [Copy and customize this project brief](examples/cinematic-canvas.json)

Ask your agent:

```text
Use the SeaMotionStudio workflow in this repository.

Read AGENTS.md and skills/seamotionstudio/SKILL.md.
Use my provided assets and customized project brief.
Choose the best available rendering method. Make a preview,
check that all movement travels in the intended direction,
then render and verify the requested platform MP4.
Report any constraints or missing tools before spending credits.
```

## 🌐 Planned SeaMotionStudio website

A friendly, local-first studio where anyone can build a project brief without writing code, preview media, find templates, export prompts and hand off to an agent. Later versions can add an actual local renderer or an optional authenticated job service.

| Section | Proposed feature |
|---|---|
| **Create** | Source preview, aspect ratio, duration, creative direction, output settings |
| **Templates** | Cinematic portraits, product reveal, motion graphics, title/intro presets |
| **Skills** | Curated skill sources and agent-readable guidance |
| **Review** | Play, loop, scrub and compare rendered revisions |
| **Export** | Project JSON, Markdown agent brief, later verified MP4 and QA |
| **Docs** | ChatGPT and Claude workflows, troubleshooting, tool requirements |

**Recommended first implementation:** a mobile-friendly static web application on GitHub Pages with a local project builder and no server-side credentials. Render jobs run in a suitable local or separately authorized agent environment; a static site itself is not an unlimited cloud render engine.

The [website roadmap](docs/WEBSITE-ROADMAP.md) contains the proposed layout, platform profiles, privacy architecture, phased releases and first sprint.

## 🔬 Quality philosophy

- **Motion first:** purposeful travel, consistent direction, believable wheel rotation, contact, parallax and light.
- **Keep the original:** preserve authorized source material and approved creative choices.
- **Preview before polish:** correct the shot before investing in final render quality.
- **Seamless by design:** periodic frame-based motion with no duplicate paused endpoint.
- **Validate exported media:** probe files, decode frames, check timing, crop, seam and playback.
- **Honest outputs:** report simulated 2.5D and upscaled 4K accurately; don't claim a real platform upload or fully generated video without evidence.
- **Privacy by default:** keep private media local; request consent for third-party uploads and paid generation.

## 🗂 Repository layout

```
seamotionstudio/
├── README.md
├── AGENTS.md
├── LICENSE
├── docs/WEBSITE-ROADMAP.md
├── skills/seamotionstudio/SKILL.md
└── examples/cinematic-canvas.json
```

Planned additions: website source, reusable templates, schemas, renderer adapters, command-line tools, QA scripts and tests. Output videos and private raw artwork are intentionally excluded from Git.

## 🛣 Roadmap

- [x] v0.1 Foundation — documentation, curated references, agent workflow and draft manifest
- [ ] v0.2 Website — responsive navigation and home
- [ ] v0.3 Create — local project brief builder
- [ ] v0.4 Templates & Skills — curated catalog
- [ ] v0.5 Review & QA — video playback and report import
- [ ] v0.6 Local Rendering — reproducible MP4 and platform export
- [ ] v0.7 Agent Bridge — tested portable workflows
- [ ] v1.0 Optional Rendering Service — only after validation of hosting, cost and security

See [planned milestones](docs/WEBSITE-ROADMAP.md#milestones).

## 🤝 Contributing

Feedback, reproducible animation techniques, original or licensed sample assets, accessibility improvements, and tested agent workflows are welcome. Open an [issue](https://github.com/Sukonik/seamotionstudio/issues) with the platform, source ownership, expected motion, actual result and reproduction steps. Do not upload unreleased music, confidential artwork or credentials.

## 📜 License & credits

SeaMotionStudio uses the [Mozilla Public License 2.0](LICENSE). Upstream projects, toolchains and media retain their own licenses and terms. Links above acknowledge the skill ecosystems that informed this foundation. No wholesale third-party skill bundles are copied into this project.

<div align="center">

**SeaMotionStudio** · Developed by [Sukonik](https://github.com/Sukonik)  
*From imagination to motion.*

</div>
