---
layout: page
title: What's new
---

## 0.2.0 (2 December 2026)

### Write notes with a few clicks

- **[Note grid](instruments.html#note-grid)** on the Bass, Chords, Lead and Pad tabs (the **Note grid** button next to **Lock**). It shows one bar as a table of squares. The rows are the notes of the scale and the columns are time.
  - Click a square to write a note. Drag to the right to make it longer: the length is shown next to the mouse while you drag (*1/4*, *3/8*, *1/8 T*).
  - Click a note to take it away. Shift+click makes it an accent.
- **Grid** sets the size of a square, from **1** (a whole note) to **1/32**. **Triplet** puts three squares in the time of two.
- The squares follow the rhythm cycle: in 7 beats (3 + 2 + 2) each group has its own squares, and the beats are numbered inside each group.
- **Write:** chooses what a click changes: this bar only, every bar of the section, or every bar moved onto its own chord.
- **Bar...** copies a bar to the other bars (as it is, or on their chords) or clears it.
- A part written in the grid is locked, so **Generate** keeps it.

### Your own chords

- The row of chords above the grid shows the chord of each bar in the colour of its degree. Click a bar twice to choose another chord of the key. The parts that are not locked are written again on the new chords.
- Verse, chorus and bridge each have their own chords. The intro plays the chords of the verse, the outro those of the chorus.
- **Let Generate choose the chords again** gives the choice back. On the Song tab your chords are marked *(yours)*.

### A motif developed through the whole song

- **Use as my motif** takes the notes of one bar, with their rhythm, and builds the melody of the whole song from them. The chorus plays the motif as written, the verse moves it onto each chord, and the bridge plays it upside down and twice as slowly.
- Notes played on the keyboard (**Use my notes**) are now developed the same way, not only in the chorus.

### Finer timing

- The notes of the instruments can now fall between two sixteenths: 1/32 notes and triplets play exactly where they are written. The drums stay on sixteenths.
- Projects saved with 0.1.0 open with every note in its place.

### Other

- The application has its own icon, on Windows and on Linux.
- Blender add-on: a **Your chords** box and **Use This Bar as My Motif** in the Song step (Expert). Notes are drawn in the MusicVisor window.

## 0.1.0 (1 December 2026)

- First public version, for Windows and Linux: standalone application and VST3 plug-in.
