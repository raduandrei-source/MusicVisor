---
layout: page
title: What's new
---

## 0.4.0 (5 December 2026)

### Play along with your own recording

- **[Project › Your own recording › Add my recording to the song...](recording.html#add-your-recording)**: a song you played yourself, without a metronome (voice, guitar, piano, harmonium, organ), becomes one more row of the Timeline. The song follows its beats, also where you sped up or slowed down.
- The beats are kept even: one steady tempo when it fits your playing, otherwise a tempo that changes slowly, each checked against the notes of the recording. The recording's loudness is evened out and the accompaniment steps back while it plays, so your playing stays in front.
- The bars are followed through the whole song: a held note heard as two beats, or a beat missed, no longer moves the bars for the rest of it. The cycle list also offers the most likely cycle half a bar later, for a melody whose lines start in the middle of the bar.
- The tuning of the recording is heard: a voice or an old recording a little above or below A 440 gets its key right, and the accompaniment is tuned to it.
- MusicVisor listens to it on your computer and says what it heard: the tempo and how far it moved, the key, the cycle (with other likely cycles to choose from), a chord on every bar and the sections.
- **Make the accompaniment** writes a song on what was found. Tell it what you play (guitar or piano, voice, both, organ or harmonium) and that part stays silent. Use the key, chords and sections, only the key and chords, or only the beats. One **Ctrl+Z** takes it all back.
- **[Tap the beat](recording.html#tap-the-beat)**, for organ, harmonium or very free playing: press the space bar on the beats while the recording plays. A minute of taps is enough; each tap is moved onto its note.
- The [recording row](recording.html#the-recording-row): **M** and **S**, drag it to line it up, and a menu with volume, moving by 10 ms, 50 ms or a beat, the song as long as the recording, and a steady tempo.
- **Export** includes the recording, and with one file per instrument it gets its own file, *My recording*. A project remembers the recording and its beats; if the file was moved, **Find the file...** shows MusicVisor where it is.
- Blender add-on: the **Your Recording** step, with the same listening, choices and accompaniment. **Tap the Beat** opens the MusicVisor window.

## 0.3.0 (3 December 2026)

### Longer songs, flexible sections

- **[Length](song.html#structure)** on the Song tab: from 30 seconds to 15 minutes. The structure is built again to last that long, always ending on a chorus. **Intro** and **Outro** can be 4, 8, 16 or 32 bars; 8 bars play all their chords once.
- Sections can be 4 to 32 bars long. A section longer than 8 bars plays its chords again.
- In the [section bar](window.html#editing-sections-in-the-bar): drag a section to move it, drag its right edge to make it longer or shorter (in steps of 4 bars). Right-click a section: **Insert a copy before / after**, a variation, its length.
- The mouse wheel [zooms](window.html#zoom) the section bar and the Timeline; **Ctrl** + wheel moves along the song. The music keeps playing.
- The [song's length](window.html#song-clock) is shown next to the MusicVisor name. While playing it shows the time left; click it for the time played, double-click it to type a new length.

### Transitions

- **[Style](sound.html#styles)** chooses the family Auto picks from: **Varied**, **Drum fills**, **Build-ups**, **Soft** (no rising noise), **Breaks**, **Hand drums**.
- Each hand-over has an **On** / **Off** button ([Between the sections](sound.html#between-the-sections)); **All on**, **All off** and **Set every one** change them all at once.
- The Drums tab has the transitions along the bottom: on/off, style and riser level.
- **[Starting fade](window.html#fades)**: the song can rise from silence over its first bars. Drag its handle in the section bar, or right-click the bar for its curve.

### Other

- Options, Play, Record and Generate have small pictures and explanations.
- Blender add-on: **Length**, **Intro** and **Outro** in the Structure step, sections of 4 to 32 bars, the transition **Style**, **All on (Auto)** / **All off** and the **Starting fade**.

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
