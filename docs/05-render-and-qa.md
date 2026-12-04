# 5. Render and automated QA

## Render

- 30 frames per second, rendered in parallel across many processes.
- Output is encoded as HEVC and kept under 30 MB.

## Automated checks

- Audio level and loudness.
- The last frame flows into the first (loop check).
- Sound starts within the first tenth of a second.
- Text sizes and safe areas.
- Still moments.
- Joint angles.

A render that fails any check goes back to the stage that caused it.
