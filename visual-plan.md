# Visual & Interaction Plan

Palette (locked): ink `#101418`, warm graphite paper `#EDEAE3`, leaf green `#2E7D4F`, signal amber `#E8A13D`. Type: IBM Plex Mono (craft backbone) + Archivo (grotesque display). Editorial asymmetric layout; left rail = live commit-graph nav that grows as you progress (SVG + GSAP).

| Section | Treatment |
|---|---|
| Hero | Three.js animated 3D commit DAG — nodes spawn, branch, merge on a slow loop; parallax on pointer. Hero image (Higgsfield) as backdrop texture. |
| 0–1 Mental model | GSAP ScrollTrigger: timeline morphs into a graph; branch label sliding along commits ("a branch is a label"). |
| 2 Team loop | Interactive 7-step stepper; each step animates on the shared branch diagram (branch off, commits appear, PR panel opens, CI light, merge). Progress dots = commits. |
| 3 Merge strategies | Side-by-side animated SVG DAGs: merge commit / squash / rebase, replayed on click. |
| 4 Conflicts | Interactive mini-exercise: real conflict markers, user clicks Current/Incoming/Both/Custom; feedback explains intent-based resolution. |
| 5 CI | Animated pipeline ladder: lint→unit→build→integration→deploy, sequential status lights, timing bars; red-X branch demo. |
| 6 Branch vs fork | Two-column animated diagram: same-repo PR vs fork→upstream PR; remotes labeled. |
| 7 Other models | Spectrum slider: GitFlow ⟷ GitHub Flow ⟷ trunk-based, DAG redraws per model. |
| 8 Compose | Layer-merge animation: base/override/prod/ci YAML sheets slide and merge; env toggle re-composes the effective config. |
| 9 Solo | Two-machine ritual animation: laptop A/B syncing through origin; arrive/leave checklists. |
| 10–11 Reference | Sticky-header table + glossary; no animation. |

Media: 1 hero image, 2–3 section texture images (Higgsfield → here.now), per-section narration audio (~9 clips), all hosted on here.now, linked by URL.

Engagement: section-complete ticks on the commit-graph nav (progress/endowed-progress effect), per-section narration play buttons, interactive checkpoints ("try it" quiz moments) — no certificates.
