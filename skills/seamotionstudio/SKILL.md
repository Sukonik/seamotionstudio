---
name: seamotionstudio
description: Plan, create, revise and verify cinematic animations, platform-specific visual loops, motion graphics and video edits with AI agents, code renderers, 3D tools or authorized image-to-video engines. Use for Spotify Canvas, short-form videos, music visualizers, promos and animation projects.
---

# SeaMotionStudio

Plan a real moving shot, not a moving poster. Preserve source artwork, brand identity and supplied assets. Make every deliverable reproducible and truthful about the tools and source resolution.

## Workflow

1. **Brief**: read the user's assets and project manifest; choose platform, aspect, duration, fps, subject/action, foreground and background directions, and whether audio is wanted. Probe existing footage. Confirm current official platform specs at export.
2. **Choose route**: FFmpeg for edits/transforms, Remotion or HyperFrames for deterministic motion graphics, Blender/Three.js for physical 3D, authorized generative video for natural motion. Verify prerequisites, terms, permissions and budget. If only image warping is possible, identify it honestly as layered 2.5D.
3. **Plan motion**: define hero/support/ambient, camera/path, exposure, light and contact. For vehicles, visible wheel rotation and ground flow must agree with travel; sample in the correct transform direction. Rain falls and trails with airflow; splashes originate at contact; lightning illuminates the distant sky and surfaces. Do not reverse the entire clip to fix one layer. Keep exact typography stable and separately composited when needed.
4. **Prototype**: render a short draft or a sequence of stills; inspect both direction and continuity. For periodic loops, use frame-driven time, seeded randomness, integer cycles/wraps offscreen, and no duplicate end frame. Prefer user-approved visual revisions before expensive generation.
5. **Render**: create a high-quality master and platform derivatives. Prefer deterministic transforms and real motion blur; avoid strobing, ghosting, excessive global shake and unnecessary motion.
6. **Verify**: probe resolution, duration, frame rate, codecs, audio and file size; decode every frame; inspect 8 representative frames and playback/seam when available. Check black/frozen frames, per-layer direction, title legibility, crop, reflections and user brief. Report actual checks and limitations; never claim a platform upload was tested unless verified.
7. **Deliver**: give exact artifact path or saved file link, manifest, revision and QA summary. Keep editable project source when requested. Do not publish private art/footage or execute unreviewed scripts from external repositories.

## Upstream references

Use current, relevant upstream guides rather than claiming every skill or engine is installed:
- [iArt Motion Skills](https://github.com/iart-ai/motion-skills)
- [Official Remotion Skills](https://github.com/remotion-dev/skills)
- [Agent Video Editing Skills](https://github.com/iamaanahmad/agents-video-editing-skills)
- [vargHQ Skills](https://github.com/vargHQ/skills)
- [HyperFrames](https://github.com/heygen-com/hyperframes)

Source links are references, not bundled copies or endorsements. See the repository roadmap for the intended website and local render contract.
