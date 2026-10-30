# VISUALIZER.4D-FaceBall principles

VISUALIZER.4D-FaceBall holds no code. It is a manifest (`display.json`) naming one screen of the Scanalyzer web app
— the response ball: three acoustic axes plus a pull toward one of the 32 faces of a truncated icosahedron for the sample's response class, and the blendshape inspector — and filing it under `Softapps/VISUALIZER/`. Ecosystem rules are in the monorepo's
`Documentation/🏛Philosophy/` (*Soft Apps*); this page names what this folder keeps.

## The rules it keeps

1. **One build, many windows.** The screen is written once, in
   `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/components/FaceBallTab/FaceBallTab.tsx`; this folder points at it with a deep link
   (`?solo=1#/faceball`), chosen by `tabFromHash()` (`Web_Front/src/App.tsx:40`) from `TAB_IDS`
   (`:38`). Nothing is copied.
2. **The shell owns navigation.** With `?solo=1` the app hides its own header and tab strip and asks
   the shell to open another screen by `postMessage({ apkos: 'scanalyzer', … })`
   (`Web_Front/src/soloWindow.ts:41`), answered by
   `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.
3. **A manifest, not a module.** This repository declares where the screen is; the code lives in
   exactly one place.
4. **Soft front, no hardware.** The screen reads analysis records and plays audio through the app's
   shared `<audio>` element; it writes to no device and no bus topic.

## Where it breaks them

- **The launcher opens a folder, not the screen.** Under `Softapps/` the catalogue reads `entry`
  and `tech`, not `app` (`APP_MANIFEST` note, `PODS/POD.THIN/WEB.OsApi/SRC/server.py:2765`); this
  manifest has no `entry`, so `walk_project()` (`:3842`) lists it as a `folder` app that opens the
  directory. `PODS/POD.THIN/OS/Scanalyzer 4D/display.json` (id `Scanalyzer_4D`) frames the same URL and is what puts a window on the desktop (`list_displays()`, `PODS/POD.THIN/WEB.OsApi/SRC/server.py:610`, walks the OS tree only).
- **`arraysIn`, `dataOut`, `dataChannels` are read by nothing.** They are descriptive;
  `apkos/scanalyzer/handoff` is a `postMessage`, not an MQTT topic.
- **The description is not this screen.** `display.json` says samples "move through space by acoustic envelope trajectory over time"; the code places them by three axes and a pull toward their response-class face.
