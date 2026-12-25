# 4D Face Ball manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The 4D Face Ball window shows three measured values as space. The fourth value is a face of a 32-face ball. Each sound moves toward the face of its response.

This repository holds no program. It marks the place of the **4D Face Ball** tile. The screen is part of SCANALYZER.

## Before you start

- The operating system shell must run.
- SCANALYZER must have a sample collection.

## Start the window

1. Open the operating system shell.
2. Open the Launch Pad.
3. Press the **4D Face Ball** tile.

## The screen

![The screen that the 4D Face Ball tile opens, with no data](../%F0%9F%93%B8Shots/4d-face-ball-screen.png)

The picture shows the window with no samples and no host data. The bottom row is the Scanalyzer footer.

## Operate the window

1. Scan or load a sample collection in Scanalyzer.
2. Open the **4D Face Ball** tile.
3. Select the X, Y and Z fields and the Face field.
4. Move the **Category pull** slider to move points toward their faces.
5. Click a face in the list to show it alone.
6. Click a sample to see its response timeline.

The selected sound has a blendshape timeline. One trigger starts for each hit in the file.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| "The data sent has no records." | No samples are loaded or selected | Scan a folder, or widen the scope |
| The tile is missing | The Launch Pad snapshot is old | Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py` |
| The window shows no viewer | The viewer files are not served | Check VISUALIZER.Like.audio `dist/` |

## Limits

- The window shows only the samples that SCANALYZER sends to it.
- To change the tile, edit the display file of the operating system, not this repository.
