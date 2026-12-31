# SeaMotionStudio — Website & Agent Integration Roadmap

**Status:** Planning; not a deployed or implemented application yet.

## Product promise

A creator uploads authorized artwork or footage, chooses an output platform, states the motion they want, and gets a portable project brief that ChatGPT, Claude or another agent can execute. The studio makes the work reviewable and reproducible; it is not a promise of native generative video or unlimited free rendering.

## Website information architecture

| Page | Purpose | MVP capability |
|---|---|---|
| Home | Explain the studio and its local-first approach | Start a project; see example presets |
| Create | Choose source, creative intent, platform and renderer | Guided brief builder; local preview of source media |
| Templates | Browse reusable production starting points | Filter by visual style, duration and platform |
| Skills | Browse vetted upstream skills and SeaMotionStudio workflows | Link originals; explain roles, requirements and attribution |
| Review | Inspect output and compare revisions | Local video player, loop toggling, frame scrub, manual checklist |
| Export | Prepare render and QA handoff | Download project JSON and Markdown prompt; copy commands |
| Docs | Guide ChatGPT, Claude and other clients | Setup, limitations, troubleshooting, contribution guide |

## Design direction

Ocean-inspired studio: deep navy, pale sea glass, restrained cyan highlights, clean typography. A large preview stage is the default visual focus; small screens use a single column with expandable settings. No decorative controls that cannot act. Use locally stored synthetic or contributor-authorized examples. Accessibility: keyboard navigation, visible focus, readable contrast, reduced-motion preference and labeled inputs.

### Core screen: Create

```
┌───────────────────────────────────────────────────────┐
│ SeaMotionStudio     Create   Templates   Skills   Docs │
├──────────────────────┬────────────────────────────────┤
│ Project              │                                │
│ Source art / footage │           PREVIEW               │
│ Platform             │        aspect-ratio frame      │
│ Motion brief         │                                │
│ Render method        │    play / pause / frame scrub  │
│ Quality / duration   │                                │
│ [Build project]      │      [Export agent brief]       │
└──────────────────────┴────────────────────────────────┘
```

## Architecture and security boundaries

### Phase A — static GitHub Pages MVP

- TypeScript + Vite; React if justified by interactive state. Static assets and site build with GitHub Actions. No mandatory account, server or API keys.
- Project JSON validated with a versioned schema; local browser project state; if local persistence is used, explicitly offer clear/export actions.
- Source preview uses browser-local files/object URLs. No uploads, secrets, expensive rendering, arbitrary code execution or model API calls in a static site.
- Export a portable project manifest and Markdown handoff. An agent consumes the files and renders using its own authorized local/runtime tools. Include capability report and missing prerequisites.
- Never imply ChatGPT or Claude can automatically receive private browser files. A user attaches files or authorizes an integration. A website link is not an installed agent skill.

### Phase B — reproducible local render workspace

- Add typed CLI commands for validate, preview, render, and QA; immutable outputs under revision folders.
- Choose appropriate routes: FFmpeg for editing, Remotion or HyperFrames for deterministic motion, Blender/Three.js for 3D; add optional generator adapters only when actual access and provider terms permit.
- Start with one deterministic motion template (cinematic portrait loop using licensed demo art). A second project expands to a landscape title/intro. Each template advertises capabilities and limitations.
- Wire actual MP4 results, decode checks and contact sheets to the Review page through user-selected local files or explicit local bridge.

### Phase C — agent interoperability

- Publish portable Agent Skills folder, AGENTS.md, Claude-compatible handoff guidance, and a stable JSON contract.
- Local CLI integration first; optional authenticated MCP server later with narrow tools (project validation, list templates, preview/render approved local projects, fetch QA report).
- No arbitrary shell endpoint. Validate inputs, confine work directories, sanitize paths and URLs, restrict subprocess arguments, impose CPU/time/file limits. Never pass raw secrets to prompts or logs.
- Offer explicit consent and cost estimates before paid external model generation or third-party media transfer. Keep files local unless authorized.

### Phase D — optional server/worker

- Separate website from render workers: authenticated API, queue/job ID, isolation, quotas, cancellation, explicit media retention/deletion and signed result links.
- HTTPS, server-side credentials, worker permission isolation, audit events, rate limiting, bounded input sizes and content-type validation. Do not expose an unauthenticated render service or public buckets.
- Explore hosting, cost and licensing only after local MVP proves useful. Cloud rendering is optional.

## Planned platform profiles

These are **starting choices**, not official guarantees. Validate against current platform specifications and account-specific limits before export.

| Profile | Suggested initial framing | Default starting brief |
|---|---|---|
| Spotify Canvas | 9:16, 576×1024 or match approved existing format | 7-second silent loop, 30 fps, H.264 MP4 |
| Instagram Reels / TikTok / YouTube Shorts | 9:16, 1080×1920 | Short vertical edit with safe text areas |
| YouTube video | 16:9, 1920×1080 | Landscape narrative, configurable duration/audio |
| Square social post | 1:1, 1080×1080 | Square visual or teaser |
| Landscape/website hero | 16:9 or configurable | Silent, lightweight, optional looping |
| Master archive | Portrait 2160×3840 or landscape 3840×2160 | Master, not necessarily an upload format |

## Milestones

| Release | Deliverable | Acceptance criteria |
|---|---|---|
| v0.1 — Foundation | README, upstream index, own Agent Skill, project schema draft | One example can be understood by both ChatGPT and Claude; all links resolve; no claim of working app |
| v0.2 — Website shell | Responsive GitHub Pages home and navigation | Keyboard/mobile usability; public docs; no unfinished buttons represented as working |
| v0.3 — Brief Builder | Source preview, platform choice, motion/technical settings | Valid JSON + copyable brief; import/export round trip; no network upload |
| v0.4 — Template & Skills Library | Curated source cards and first 2 templates | Source/requirements displayed; unavailable engines labeled |
| v0.5 — Review & QA | Comparison, loop playback, frame scrub, QA report import | Detect mismatch and seam flags; review clearly separates technical checks from subjective quality |
| v0.6 — Local Renderer | CLI + reproducible MP4/manifest/QA | Two clean demo outputs; verify 7-second silent Canvas and landscape intro; rerender works |
| v0.7 — Agent Bridge | Tested ChatGPT/Codex & Claude workflows | Same project contract, explicit capability negotiation and permissions |
| v1.0 — Optional worker path | Only if approved and funded | Secure authenticated job API, quotas, cancellation, privacy and deployment documentation |

## First sprint

1. Build responsive home and route skeleton; link working pages only.
2. Implement draft manifest validation and export, local media selection/preview.
3. Add platform preset selector with spec-review dates and custom settings.
4. Add a clear agent prompt that includes source filenames, direction, constraints and desired output artifacts.
5. Test mobile/desktop, keyboard access, empty/invalid inputs, import/export and lossless preservation of user-entered values.

See [AGENTS.md](../AGENTS.md), [example brief](../examples/cinematic-canvas.json), and [SeaMotionStudio skill](../skills/seamotionstudio/SKILL.md).
