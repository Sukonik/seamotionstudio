# SeaMotionStudio — Agent instructions

SeaMotionStudio is a public MPL-2.0 project supporting video creation with AI coding agents and local rendering tools. The website and render engines are planned unless a working implementation is explicitly present.

## Start here

1. Read [README.md](README.md), [website roadmap](docs/WEBSITE-ROADMAP.md), and [the portable skill](skills/seamotionstudio/SKILL.md).
2. Preserve the user's source files. Inspect tool availability, permissions, assets, package versions and platform constraints before choosing a renderer. Use current official docs for changing APIs.
3. Use the project brief format in [examples/cinematic-canvas.json](examples/cinematic-canvas.json). Keep source media references local, not copied into public Git history. Record motion direction, camera, contact effects and output profile.
4. Prefer an inexpensive deterministic prototype, then final render and QA. No invented progress, native resolution, upload success, or generative capabilities.
5. Keep changes focused and test meaningful behavior. Document relevant setup and decisions; never publish private footage, music, API keys, user-specific creative work or secrets. Respect user authorization and copyright.
6. Do not run unreviewed third-party installers or code. Link upstream skills, review and preserve licenses for anything incorporated, and ask before paid jobs or external transfer.

## Agent handoff

ChatGPT/Codex and Claude can use this repo as project context. Read the portable SKILL.md, attach or authorize actual assets, and use a manifest to tell an agent what to build. A hosted website cannot grant additional model access or local rendering tools. Validate actual availability each session.

Suggested request:

> Use SeaMotionStudio's agent workflow. Read my project manifest and use the files I supplied. Confirm the feasible rendering method, produce a preview, correct physical direction and loop seams, then export a verified MP4 with the project source and QA findings.

## Build conventions

- Website: local-first static client until a secure worker is deliberately introduced.
- Render engines: adapters, not hard-coded assumptions; report unmet prerequisites.
- Output: versioned MP4 files and QA reports; ignore private assets, cache, renders and .env.
- A preview is not a platform-certified upload. Record which checks actually passed.
