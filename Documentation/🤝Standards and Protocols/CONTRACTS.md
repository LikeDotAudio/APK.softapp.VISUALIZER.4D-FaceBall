# VISUALIZER.4D-FaceBall contracts

This repository has no code. The contracts below are kept elsewhere and name this folder.

## Launcher contract

`PODS/POD.THIN/OS/Scanalyzer 4D/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.4D-FaceBall"`. `launcher_mirrors()` and `walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`, `:270`) then take the display's name, icon, description, group, stage and the other mirrored fields (below) as this folder's manifest.

## Window

| Item | Value |
| --- | --- |
| Display id | `Scanalyzer_4D` |
| Topic | `APK.audio/Gui/Display/Scanalyzer_4D` |
| Route | `#/scanalyzer-4d` |
| Group | Data Process / 2 · Views, stage 10 |
| App | `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/faceball` |

## Viewer contract

The window frames VISUALIZER.Like.audio `4d.html` over `viz.like.audio/host@1` (`SCANALYZER.Like.audio/Web_Front/src/components/FaceBallTab/FaceBallTab.tsx:10`). See that repository's CONTRACTS.

Records carry `Response` (declared in `RESPONSES` order, so face i is `RESPONSES[i]`), `Family` for face colour, `UCS shade` for dot colour, and every feature of `axes.ts` (`components/FaceBallTab/faceRecords.ts`).

## Window messages (solo mode)

The app is framed with `?solo=1#/faceball`: one screen, no tab strip (`SCANALYZER.Like.audio/Web_Front/src/soloWindow.ts:29`; tab ids in `App.tsx:42`). It posts `{apkos:'scanalyzer', action:'ready', tab}` and `{apkos:'scanalyzer', action:'open', tab, name}` to the parent (`soloWindow.ts:39`-`58`); the shell sends `{apkos:'scanalyzer', action:'pick', name}` back (`PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`). The shell posts with target `*` and its listener does not check the origin.

## Mirrored manifest fields

`launcher_mirrors()` copies `name`, `icon`, `description`, `group`, `subGroup`, `stage`, `role`, `feeds`, `requires` (`apps.py:231`) and builds `route` as `#/` plus the slug of the display id (`:235`). `kind`, `class`, `topic` and `app` are not copied. A folder's own `display.json` would take precedence.

## Stored view

localStorage keys `scanalyzer_faceball_v2_<key>` for `x`, `y`, `z`, `signs`, `color`, `corners`, `cornerPull`, `pull`, `outline`, `faceIntensity` (`components/FaceBallTab/faceRecords.ts`).

## Audit coverage

Read: `README.md` and this page (the repository has no source, config or script file), and, outside it, `PODS/POD.THIN/OS/Scanalyzer 4D/display.json` with the code cited above (cited parts only). Not read: the other `Documentation/` pages and the screenshots.
