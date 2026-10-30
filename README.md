# 4D Face Ball Visualizer (`VISUALIZER.4D-FaceBall`)

> **Type**: manifest-only softapp folder — a `display.json` and this README, no source
> **Opens**: the OS window `Scanalyzer 4D` (`route` `#/scanalyzer-4d`), which frames `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/faceball`
> **Screen**: the **4D** tab (`#/faceball`) of [`SCANALYZER.Like.audio`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front)

---

## 📌 What this folder is

This repository holds no executable code. It names one screen of the
Scanalyzer web app and files it in the softapp tree under `Softapps/VISUALIZER/`.
The Scanalyzer's hub folder `SCANALYZER.Like.audio/08_VISUALIZERS/` links back
here with a symlink.

### The screen it names
The response ball plus the blendshape inspector (`FaceBallTab/FaceBall.tsx`): three acoustic axes, and the sample's response class as a fourth, non-spatial dimension — a pull toward one of the 32 faces of a truncated icosahedron. At pull = 0 it is the plain scatter; at pull = 1 each sample sits on its own face. The inspector plays the selected sound's facial response over time, driven by the per-transient ADSR slices.

Implementation: `../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/components/FaceBallTab/FaceBallTab.tsx`, chosen by `tabFromHash()` in
`../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/App.tsx`.

`?solo=1` is the Scanalyzer's one-screen mode (`../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/soloWindow.ts`): the
app hides its own header and tab strip, because the window it sits in already
has a title, and asks the shell to open the other screen ("Examine this")
instead of switching tabs.

### Who reads this `display.json`
- **The application menu.** `walk_project()` / `place_app()` in
  `PODS/POD.THIN/WEB.OsApi/SRC/server.py` walk the repo into
  `OS/system/project-apps.json`. They read `name`, `icon`, `description`,
  `stage`, `role`, `feeds`, `subGroup` and `group`, and look for `entry`/`tech`.
  The folder has no entry marker; its manifest is a pointer, `route` `#/scanalyzer-4d`
  (PLAN-3415.01), so it is listed at pipeline stage `10` and
  `OS.launchApp` (`PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js`)
  opens the OS window `PODS/POD.THIN/OS/Scanalyzer 4D/` instead of the folder.
- **The OS desktop.** The window the APK.audio OS shell opens is not this folder's: it is `PODS/POD.THIN/OS/Scanalyzer 4D/display.json` (id `Scanalyzer_4D`, `kind: "web"`), which frames the same URL. `list_displays()` in `WEB.OsApi/SRC/server.py` walks the OS tree only, so that file — not this one — puts the window on the desktop and gives it its `topic`.

---

## ⚙️ Manifest Metadata

- **id**: `Scanalyzer_4D` · **group**: Scanalyzer · **subGroup**: 2 · Views · **stage**: 10 · **kind**: `visualizer` · **class**: `execution`
- **Description**: EXECUTION: DEVICE UNDER TEST — Animated time-dimension spatial cloud. Samples move through space by acoustic envelope trajectory over time.
- **Arrays In**: `time_series_trajectories`, `envelope_points`
- **Data Out**: `trajectory_frame`, `active_sample_node`
- **Data Channels**: `APK.audio/Gui/Display/Scanalyzer_4D`, `apkos/scanalyzer/handoff`
- **Topic**: `APK.audio/Gui/Display/Scanalyzer_4D`

### Where the manifest says more than the code
- The manifest's `description` ("Samples move through space by acoustic envelope trajectory over time") does not describe this screen: the code places samples by three acoustic axes and a pull toward their response class's face; nothing moves them along an envelope trajectory.
- `arraysIn`, `dataOut` and `dataChannels` are read by nothing in the tree (no code under `PODS/` reads those keys); they are descriptive only. `apkos/scanalyzer/handoff` is not an MQTT topic: the Scanalyzer's hand-off to the shell is a `postMessage` of `{ apkos: 'scanalyzer', … }` (`Web_Front/src/soloWindow.ts`), answered by `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.

---

## 🏛 Philosophy

- **One build, many windows.** The screen is written once, in the Scanalyzer;
  this folder (and its OS display, where one exists) only point at it with a deep link
  (`?solo=1#/faceball`). Nothing is copied — see `../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/App.tsx`
  (`TAB_IDS`, `tabFromHash`).
- **The shell owns navigation.** In solo mode the app drops its own tab strip
  and pushes "open that screen" sideways to the shell rather than inward
  (`../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/soloWindow.ts`). An unanswered push leaves the page working: the
  standalone tab strip is still there without `?solo=1`.
- **Soft front, no hardware.** The screen reads analysis records and plays
  audio through the app footer's shared `<audio>` element; it writes to no
  device and to no bus topic.
- **The folder's own word.** `place_app()` prefers what this `display.json`
  says (`name`, `icon`, `stage`) over the central placement map, so the folder
  files itself.

---

## 📚 Wiki
The depth lives in the wiki: [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

## 🛣 Plans

None in this repository. Plans live in
`Documentation/🛣Roadmap/roadmap.htm` at the APK.audio root.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
