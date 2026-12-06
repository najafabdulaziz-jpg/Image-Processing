# README

## Note

The `.ipynb` notebook does not include the answers to the discussion questions below. But the answers are in the report.

## Short Discussion

### 1. Why do we convert the image to grayscale?
Thresholding only needs one brightness value per pixel. Converting the 3-channel (BGR since we used cv2) image to grayscale gives it that, and it also makes processing simpler and faster. Colour doesn't help here, because the job is just to tell black shapes from a white background.

### 2. Why is inverse binary thresholding suitable for these images?
The shapes are dark (black/low intensity) and the background is bright (white/high intensity). `THRESH_BINARY_INV` flips the result, so pixels below the threshold become 255 (white) and the background becomes 0. The shapes then show up as white foreground, which is what `findContours` expects to find.

### 3. What is the purpose of morphological opening?
Opening is erosion followed by dilation. It wipes out small isolated white noise specks and leaves the larger shapes at their original size and form. These images are already clean, so the result looks almost identical to the binary image.

### 4. How does contour detection help identify individual shapes?
`findContours` follows the boundary/edge of each connected white region. With `RETR_EXTERNAL`, every separated shape gives exactly one outer contour. That lets you draw, number, measure (area, centroid), and count each shape individually. An area filter then discards tiny false regions.

### 5. Does your detected count match the expected count? If not, what could be the reason?
For the assigned image (`shapes_01.png`) yes: 8 detected and 8 expected.

A mismatch could be caused by:
- overlapping or touching shapes merging into one contour
- a poorly chosen threshold
- noise getting past the area filter
- a `MIN_AREA` value that is too large
