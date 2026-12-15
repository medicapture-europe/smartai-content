# FilmGrid

Available since firmware FW 261210.
FilmGrid turns a paused video into a 3 × 3 grid of nine video frames. The current frame sits in the center. Four frames before it and four frames after it surround it (consecutive frames, or every 2nd, 3rd, 4th or 6th frame), so you can see what happened just before and just after a moment without scrubbing back and forth.

## Why use FilmGrid

FilmGrid helps with endoscopic evaluations such as **videostroboscopy**, **laryngoscopy** and **FEES** (Fiberoptic Endoscopic Evaluation of Swallowing), and with **MBSS** (Modified Barium Swallow Study) analysis.

- **Swallowing studies (FEES, MBSS):** see the onset of the swallow, bolus transit, penetration or aspiration, and residue frame by frame. The moments before and after the event appear side by side.
- **Vocal folds (videostroboscopy, laryngoscopy):** compare vibration phases, glottic closure, and mucosal wave across consecutive frames, from the start of phonation onward.
- **Documentation:** save the whole grid as one snapshot and attach it to the study.

## Quick start

1. Open a recorded video and **pause** it.
2. Tap the **FilmGrid** button (3 × 3 squares icon) in the left control column, above the `<1` frame-step button.
3. The grid appears, centered on the paused frame.
4. Choose the frame spacing (**1**, **2**, **3**, **4** or **6**) in the pill above the button.
5. Tap the FilmGrid button again to return to the single frame, or press **Play** to resume playback.

## Grid layout

With spacing **S**, the cells show these frame offsets from the current frame:

| | | |
|:---:|:---:|:---:|
| −4S | −3S | −2S |
| −1S | **0 (current)** | +1S |
| +2S | +3S | +4S |

- Read the cells left to right, top to bottom, like text: time runs forward.
- **Spacing 1** shows nine consecutive frames. **Spacing 6** covers 49 frames (about 1.6 s at 30 fps), so you see a longer span at lower time resolution.
- A thin white line edged in black separates the cells, so the border shows on dark and bright frames alike. The grid has no labels, timestamps or highlight, so nothing covers the anatomy.
- The grid is scaled to fit between the side controls and above the playbar, so no control covers a cell. The rest of the screen is black. The folder and file name are hidden while the grid is on.
- Near the start or end of the video, cells outside the video are solid black.
- The spacing you pick stays selected until you leave the video.

## Navigation

All the usual review controls keep working and move the grid:

| Action | Effect in FilmGrid |
|---|---|
| Drag or tap the **seekbar** | Re-centers the grid on the new time, moving in whole steps (the spacing in frames). While dragging, the grid keeps updating: each new set of frames shows as soon as it is decoded, then the newest thumb position is decoded next. |
| `<1` / `1>` buttons, or `[` `]` `-` `+` and the media previous/next keys | Moves the grid by one **step**: the spacing in frames (1, 2, 3, 4 or 6). Eight cells shift over and one new frame comes in at the start or end. Touch and hold `<1` / `1>`, or hold one of these keys, to keep stepping, two steps a second, until you let go (this also works on the single frame while paused). |
| Frame number under the seekbar | Shows the number of the **center** frame (on the single frame: the frame on screen), counted from 1. |
| `<` / `>` tag buttons, `,` `.` keys, or tapping a tag on the timeline | Jumps to the **exact** tagged frame, even in videos with long keyframe intervals. |
| **Tap a cell** | Makes that frame the new center. Tapping the center cell does nothing. |
| **Fullscreen** | Hides the controls and enlarges the grid to the whole screen. A tap restores the controls and does not re-center the grid. |

## Zoom and pan

- **Pinch, double-tap or mouse wheel** inside any cell zooms around that spot in **all nine cells** together. For example, zoom into the glottis in one cell and every frame shows the glottis.
- **Drag** pans all cells together. The image follows your finger 1:1. The `A` `D` `W` `S` keys and fling also pan.
- The zoom level appears as usual (for example `2.0x`).
- Zoom and pan stay the same when you step frames, tap cells, jump to tags or change the spacing, so you can compare frames at the same magnification.
- Turning FilmGrid **off** keeps the zoom on the single frame. Pressing **Play** resets the zoom to 1.0x.

## Snapshots

Press the **Snapshot** button (or `F1`) to save the grid as it appears on screen: all nine cells with their current zoom and pan, and the dividers, without any controls or the black margin around the grid.

- The snapshot has the same resolution as a normal single-frame snapshot.
- The snapshot notes record the spacing, the center frame's time and the source file name.
- If the grid is still loading, you see the message *"Nothing to capture yet, please wait for the picture to load"*. Wait a moment and try again.
- Snapshot availability is the same as in normal review: it is not available to guests or for multi-file recordings.

## Leaving FilmGrid

| How | Result |
|---|---|
| Tap the FilmGrid button | Shows the single **center** frame, paused, with the zoom kept. |
| **Play** (button, Space, media play keys) | Resumes playback from the center frame, with the zoom reset to 1.0x. |
| Switch to Edit (Ctrl+E), Back, or close the video | Removes the grid. The next screen starts at the center frame's time. |

The single frame you see after leaving FilmGrid is exactly the frame that was in the center cell.

## Availability

FilmGrid is available only:

- in video **playback review** (not in Edit or Preview),
- while the video is **paused**,
- after the video has finished loading.

The button is hidden during playback. While FilmGrid is on, the Edit button is hidden.

FilmGrid adds no new keyboard shortcuts. It uses the existing ones.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The FilmGrid button is missing | Pause the video and wait for it to load. The button doesn't appear in Edit or Preview. |
| A toast appears and the grid doesn't open or closes | The file can't be decoded frame by frame (for example, it has no frame index or the decoder failed). Normal playback still works. |
| Black cells | The cells fall before the first frame or after the last frame. This is expected. Rarely, a damaged frame that can't be decoded also shows as a black cell; the other cells still work. |
| The grid takes a moment to update while scrubbing | Frames far from the current position are decoded from the nearest keyframe. Videos with long keyframe intervals take longer. Frames around the paused position are decoded in the background as soon as you pause, so opening the grid, stepping and changing the spacing are instant. Right after you pause, the first grid can take a fraction of a second. |
| Zoomed cells look soft | To save memory, each cell image is decoded at up to 1280 × 720 pixels. |


