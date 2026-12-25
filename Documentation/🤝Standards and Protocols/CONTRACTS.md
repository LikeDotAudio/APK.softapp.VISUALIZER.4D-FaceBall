# VISUALIZER.4D-FaceBall contracts

This repository has no code. The contracts below are kept elsewhere and name this folder.

## Launcher contract

`PODS/POD.THIN/OS/Scanalyzer 4D/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.4D-FaceBall"`. `launcher_mirrors()` and `walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`, `:270`) then take the display's name, icon, description, group and stage as this folder's manifest.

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
