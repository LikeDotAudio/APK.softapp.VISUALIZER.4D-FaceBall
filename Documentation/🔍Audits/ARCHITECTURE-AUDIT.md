# 🔍 Architecture audit — VISUALIZER.4D-FaceBall (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A Softapp launcher *place*: a README and its wiki, with no manifest and no code. Its Launch Pad tile is generated from the OS display `PODS/POD.THIN/OS/Scanalyzer 4D/display.json` (`"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.4D-FaceBall"`), which frames SCANALYZER.Like.audio's `#/faceball` screen. 12 tracked files.
**What I sampled:** every tracked file (README and wiki pages).

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS display `Scanalyzer 4D` | names this folder as its `launcher`; the one source of the tile | Customer of OS (Conformist) |
| WEB.OsApi `launcher_mirrors()`/`walk_project()` | generates the tile | Conformist |
| SCANALYZER.Like.audio | the framed screen; its `SUITE/suite.json` lists this folder (the `08_VISUALIZERS` symlink is gone, `1dc4f43`) | (data pointer) |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code. The tile's single source is the OS display. |
| Boundary Integrity | 3 | N/A: no code. |
| Duplication Control | 3 | The copied `display.json` was removed on 2026-10-30 because it drifted (README, commit `ffe5abb`). There is now one source. |
| Testing & Contracts | 3 | N/A: nothing to test. Regenerating the snapshot is the check (`build_os_manifests.py`). |
| Change management | 3 | The README says where to edit, what to regenerate, and what moving the folder would break. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good: one source.** The tile comes from `OS/Scanalyzer 4D/display.json`. This folder holds no manifest, after the copy drifted and was removed (LOOSE-softapps-12-softapp-folders).
2. **Good: the change path is written down.** "Edit `PODS/POD.THIN/OS/Scanalyzer 4D/display.json` … then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/build_os_manifests.py`)" (README).
3. **Pattern to copy.** VISUALIZER.Simple-Data-Graphing and VISUALIZER.5D-MultiVector followed this shape on 2026-10-30 (their duplicate manifests are gone).
