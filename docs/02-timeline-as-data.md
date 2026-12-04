# 2. Timeline as data

The story lives in one structured file. For every line it records the time, the speaker and the panel. It also records events, counters and ages.

## Automatic checks

- No panel goes longer than 1.4 seconds without an event.
- No event is missing its counterpart on the other side.
- No two voices overlap.

## Exports

- A list of lines (for the voice stage).
- A list of sound effects (for the sound stage).

If a check fails, the timeline is fixed first. Nothing downstream starts on a failing timeline.
