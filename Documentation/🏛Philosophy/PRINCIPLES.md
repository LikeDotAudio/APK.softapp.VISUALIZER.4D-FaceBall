# Principles, VISUALIZER.4D-FaceBall

1. **One source per window.** `PODS/POD.THIN/OS/Scanalyzer 4D/display.json` is the only description of `Scanalyzer_4D`; this folder holds no copy. A copy with the same id and topic drifted, so it was removed.
2. **The tile stays where people look.** The folder is kept and the display names it with `"launcher"` (`launcher_mirrors()`, `WEB.OsApi/SRC/osapi/apps.py:235`).
3. **A pointer points by route.** The generated tile carries `"route": "#/scanalyzer-4d"`, and the Launch Pad opens that window.
4. **The view is a viewer, the meaning is the host.** The drawing is VISUALIZER.Like.audio `4d.html`; SCANALYZER decides what each sample means (`components/FaceBallTab/FaceBallTab.tsx:10`).
