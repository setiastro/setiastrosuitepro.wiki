Wipe between any two open images with a draggable vertical divider — compare processing versions, stretches, or unrelated frames side by side on the same canvas.

> **Display-only.** Image Compare never writes pixels back to your documents. Zoom, pan, AutoStretch, and the divider are all preview controls. Use History Explorer when you want to compare a history step against the current image of the *same* document; use this tool when the two images are independent views.

## 1. Overview

Open **Analysis → Image Compare…** (or the matching toolbar button). Choose **Image A** (left of the red line) and **Image B** (right). Drag the red divider to reveal more of one side or the other. Both views stay locked in pan and zoom so the same region is always under the cursor.

Typical uses:

- Compare two processing runs of the same target (e.g. different stretches or denoising strengths) opened as separate views.
- Judge a before/after pair after exporting and reopening a saved intermediate.
- Visually check alignment or framing differences between two frames of similar size.

> Prefer a rapid A↔B blink across many frames? Use the **Blink Comparator** instead. Image Compare is for a continuous wipe between exactly two images.

## 2. Choosing images

1. Open the images you want in the main window (File → Open, or any tool that creates a new view).
2. In Image Compare, pick them from the **Image A** and **Image B** dropdowns.
3. Or drag a view's **⧉** tab onto either dropdown — the same drop used by Image Combine and other view selectors.

When the window opens, Image A is the active image and Image B is another open image, at 1:1 zoom; press **Fit** to see the whole frame.

**Swap A ↔ B** exchanges the two sides without re-picking. **Refresh** reloads the current pixel data from both views after you edit one of them in the main window.

When a new image is opened or closed, the dropdowns update automatically and keep your selection when that document is still open.

## 3. Different sizes and channel counts

> If A and B have different widths or heights, Image Compare **letterboxes** both onto a common black canvas (centred) for display only. Nothing is cropped or resampled in the source documents. Mono vs colour pairs are shown as RGB so the wipe stays readable.

For a pixel-perfect wipe, use two images of the same dimensions (aligned stacks, matching crops, or history versions of one document).

## 4. Controls

> **Mouse and keyboard.** <br>**Left-drag** — move the red divider. <br>**Middle-drag**, or **Space + left-drag** — pan both images together. <br>**Ctrl + mouse wheel** — zoom in / out. <br>**Zoom Out / Zoom In / Fit / 1:1** — toolbar buttons under the preview. <br>**Toggle AutoStretch** — brighten a dark (linear) display for both sides. Display only; the documents keep their real pixels.

> **Suggested workflow.** Open the “before” and “after” views → Analysis → Image Compare → set A and B → Fit → drag the divider across stars, gradients, or noise to judge the change at the same zoom.

## 5. Related tools

- **History Explorer → Compare to Current…** — wipe a history step against the live image of that same document.
- **Blink Comparator** — blink through a folder of frames for quality assessment.
- **Image Combine** — blend two same-size images into a new result (Average, Blend, Difference, …).

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
