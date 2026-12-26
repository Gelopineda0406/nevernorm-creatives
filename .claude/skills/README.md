# Claude skills for this site

Design skills that Claude Code loads when it works on this repository.

| Skill | Source | Licence |
|---|---|---|
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design) @ `719bc4d` | Apache 2.0 |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/b9d3f30900735b7be5e679f0d50b4cc1fb87927b/.claude/skills/impeccable) @ `b9d3f30` (v4.13.21) | Apache 2.0 |
| `gsap-*` (core, timeline, scrolltrigger, plugins, performance, utils, react, frameworks) | [greensock/gsap-skills](https://github.com/greensock/gsap-skills/tree/aed9cfd) @ `aed9cfd` | MIT |
| `remotion-*` (best practices, create, render, captions, elements, markup, maps, multimedia, interactivity, studio, docs, upgrade) | [remotion-dev/skills](https://github.com/remotion-dev/skills/tree/2d81424) @ `2d81424` | Remotion licence: free for teams of up to 3 people |

Notes
- `impeccable` runs a helper (`scripts/impeccable`) that downloads its engine binary from the project's GitHub releases and checks it against `scripts/engine-checksums.txt`. Without it, the skill falls back to reading the files directly.
- The site's look is fixed: dark film-poster style, cream and warm-grey condensed type, one blue band. Use these skills to refine it, not to replace it.
- GSAP is for web animation; Remotion is for making motion-graphics videos in code. Remotion's licence and SaaS skills were left out (they cover buying a company licence and SaaS apps).
- To update a skill, copy the newer folder from its source over the old one.
