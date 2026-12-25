# VISUALIZER.4D-FaceBall character

**What it cares about:** one description of each window. This folder is deliberately empty of code.

## Voice

The README says plainly what the folder is: "Softapp launcher place — this README and its wiki, no manifest and no code."

From the host code for this window: "a single file-level envelope would make a 15-round burst wince once, slowly" (`FaceBallTab.tsx`).

## Odd choices

- A repository that exists so that a tile has a home.
- The tile is generated from a display file in the operating system, not from this folder.

## Scars

This folder once had its own `display.json`, a copy of the operating system display. The two drifted, so the copy was removed (commit `ffe5abb` holds it). The ball solid moved into VISUALIZER.Like.audio (ROAD-3571). Which category sits on which face is decided by the host.
