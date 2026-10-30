# VISUALIZER.4D-FaceBall architecture

## Using it

Open the Scanalyzer "4D Face Ball Visualizer" screen from the OS desktop window **Scanalyzer 4D**, or browse to

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/faceball
```

on a host serving the built Scanalyzer. Without `?solo=1` the full app opens on the same tab, with
its own header and tab strip.

## Files

| File | Role |
|---|---|
| `display.json` | The manifest: `id` `Scanalyzer_4D`, `group` Scanalyzer, `subGroup` 2 · Views, `stage` 10, `kind` `visualizer`, `route` `#/scanalyzer-4d` (the OS window it points at), `topic` `APK.audio/Gui/Display/Scanalyzer_4D` |
| `README.md` | Front door |

The Scanalyzer's hub folder `SCANALYZER.Like.audio/08_VISUALIZERS/` links back to this folder with a
symlink.

## How the screen is reached

```
OS desktop window "Scanalyzer 4D"
  └─ iframe APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html
        ?solo=1        → soloWindow.ts: hide header/tabs, hand-offs go to the shell
        #/faceball      → App.tsx tabFromHash() → FaceBallTab/FaceBallTab.tsx
Launcher (project-apps.json) → this folder, a pointer (`route` `#/scanalyzer-4d`) → OS.launchApp opens the window above
```

The screen's code, data and tests live in `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`; see that repository's own wiki.
