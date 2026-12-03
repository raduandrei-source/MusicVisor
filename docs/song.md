---
layout: page
title: Song and Timeline
---

The **Song** tab sets what the whole song is: style, key, rhythm cycle, structure and the balance of the parts. The **Timeline** tab shows the whole song as rows, one per instrument, and lets you put effects on a part for a few bars.

## Song tab

<figure class="screen"><img class="for-dark" src="img/song-studio.webp" alt="Song tab, Studio skin" width="1400" height="778" loading="lazy"><img class="for-light" src="img/song-paper.webp" alt="Song tab, Paper skin" width="1400" height="778" loading="lazy"><figcaption>Style on the left, structure in the middle, feel and mix on the right.</figcaption></figure>

### Style

| Setting | Meaning |
|---|---|
| **Style** | One of 18 styles. Choosing one sets its usual tempo and swing and writes a new song |
| **Substyle** | **Mixed** lets the generator choose for each part; the three others are the style's main rhythms, each with the bass, chords and melody that go with it |
| **Studio** | A whole group of instruments: the sound of every part and every drum, the volumes and the shaping. **Custom** appears when you changed instruments by hand. **Save studio as...** keeps the current group under your own name, to use in any song |
| **Key**, **Scale** | The key (C to B) and the scale: **Major**, **Minor**, **Dorian**, **Mixolydian** |
| **Cycle** | Beats per bar: 6, 7, 8 (the usual 4/4), 10 or 12. Each beat is an eighth note. The line under the panel shows how the beats are grouped, for example *7 beats: 3 + 2 + 2* |
| **Tempo** | 60 to 180 BPM |
| **Swing** | How much every second short note is delayed, for a shuffled feel |

**Changing Style, Substyle, Key, Scale or Cycle writes the song again, including locked parts.** If you liked what you had, press **Ctrl+Z**, or go back to it under **Project › Versions of this song**.

### Structure

The section buttons are the song in order, with their length in bars (*Chorus 8*). Click one to jump there; the part tabs then show that section. Point at a button to see when the section starts and how long it lasts. A long song has more buttons than fit: the list scrolls, and it follows the section that is playing.

- **Edit section** changes the selected section (the same menu opens with a right-click on the [section bar](window.html#section-bar)):
  - **Make it:** Intro, Verse, Chorus, Bridge or Outro.
  - **Length:** 4, 8, 16, 24 or 32 bars. 8 bars play all the chords of the section once; 16 bars play them twice, 4 bars play half of them.
  - **Insert a copy before** or **Insert a copy after**.
  - **Variation of every chorus** (or verse, bridge...): the parts that are not locked play a slightly different version. **New proposal for every chorus** writes them again. Sections of the same kind share their notes, so the change is heard in all of them.
  - **Remove it**, or **Back to the default song structure** (Intro 4, Verse 8, Chorus 8, Verse 8, Chorus 8, Bridge 8, Chorus 8, Outro 8).
- **Loop section** repeats the selected section instead of playing the whole song. Useful while you work on one part.
- **Transitions** switches the hand-overs between sections on or off. They are set on the [Transitions tab](sound.html#transitions-tab).
- **Length** is how long the whole song lasts at its tempo, from 30 seconds to 15 minutes. When you let go of the bar, the structure is built again to last that long: verses and choruses in turn, with a bridge now and then, always ending on a chorus. The bar shows the time and the number of bars (*3:00 (96 bars)*).
- **Intro** and **Outro**: how many bars the song opens and ends with (**None**, 4, 8, 16 or 32). 8 bars play all the chords of the section once.
- The line under them shows the chords of the selected section, for example *Chords of the chorus: D#m > F# > C# > Cdim*.

The length of the song is also shown next to the MusicVisor name, left of the section bar. See [Song clock](window.html#song-clock).

### Feel and mix

| Setting | Meaning |
|---|---|
| **Variation** | How much the parts change from bar to bar and between sections. Low: steady and repetitive. High: more fills, more changes |
| **Fullness** | Above a certain level each part is doubled an octave higher, more quietly. The chords double first, the bass last |
| **Use my notes** | Builds the melody from the last notes you played on the keyboard, or from a bar you chose with **Use as my motif** in a [note grid](instruments.html#note-grid). The chorus plays the motif, the verse moves it onto each chord, the bridge turns it upside down. **Clear** forgets it. The line under the buttons shows what was kept |
| **Drums**, **Bass**, **Chords**, **Lead**, **Pad** | The volume of each part |

## Timeline tab

<figure class="screen"><img class="for-dark" src="img/timeline-effects-studio.webp" alt="Timeline tab with three effects, Studio skin" width="1400" height="1043" loading="lazy"><img class="for-light" src="img/timeline-effects-paper.webp" alt="Timeline tab with three effects, Paper skin" width="1400" height="1043" loading="lazy"><figcaption>Three effects: Open up on the bass, a Cycle of 3 on the lead and Fade out on the pad. The bass is selected; its knobs and the selected effect are below.</figcaption></figure>

Each instrument has a row with its notes, drawn over the sections, and two **effects** layers under it. On the left of the row: its name, its instrument, **M** (mute) and **S** (solo). A muted part is not played and is left out of the exported files.

- **Click a row** to select that instrument; its knobs appear under the timeline. **Double-click** it, or press **Open instrument**, to open its tab.
- **Right-click a row** over a section for the instrument menu of that kind of section: **Variation of the chorus**, **New proposal for the chorus**, **Rhythm here, only for this instrument** (a cycle of 3, 5, 6 or 7 against the song's cycle), and another instrument in every chorus only (or verse, bridge...).
- **Click the sections bar** above the rows to play from there.
- **+ Add an instrument** under the rows adds up to six more instruments. Click one for its settings: which part it plays along with (or its own melody, recorded from your keyboard), the octave, the sound, **Remove this instrument**.

### The selected instrument

| Knob | Meaning |
|---|---|
| **Volume** | The part's volume (the same as on the Song tab) |
| **Drift** | Tilts the part's sound: to the left darker, to the right brighter and thinner. *Neutral* in the middle |
| **Distortion**, **Crush** | The same shaping as on the part's tab (not for drums) |

Every knob follows the mouse wheel; **Shift** gives finer steps; **double-click** resets it.

### Effects on the timeline

Click an empty place in an effects layer to add an effect there. Effects snap to whole bars, so they always start and end with the rhythm cycle. Drag a block to move it, drag its right edge to make it longer, right-click it for more. When an effect is selected, its settings are next to the instrument's knobs: **Effect** (the kind), **Amount**, **- 1 bar** / **+ 1 bar**, **Delete** (or the **Delete** key). The text on the right explains the selected effect.

| Effect | What it does |
|---|---|
| **Open up** | Frequency drift: the sound starts dark and opens up until the end of the effect |
| **Close down** | Frequency drift: the sound gets darker and darker, then snaps open again |
| **Brighten** | Frequency drift: the sound gets brighter and thinner towards the end |
| **Fade in** | The part comes in gradually |
| **Fade out** | The part fades away, then returns |
| **Mute** | The part is silent for these bars |
| **Echo** | The part is sent into the delay |
| **Space** | The part is sent into the reverb |
| **Distortion** | The part is driven harder for these bars |
| **Cycle of 3**, **5**, **6**, **7** | Rhythm drift: this part repeats every 3 (5, 6, 7) beats while the others keep the song's cycle. When the effect ends, everyone meets again on the first beat |

For a cycle effect the help text says how many bars make a clean landing on the first beat, for example *"For a clean landing make it 3 bars long"*. A cycle must be shorter than the song's cycle.

### Fades of each instrument

The wheel zooms here too, as in the [section bar](window.html#zoom): the wheel over the rows zooms around the mouse, **Ctrl** + wheel moves along the song. Over the names on the left the wheel scrolls the rows.

Each row ends with the same two fade handles as the section bar. Move them to give one instrument its own ending fade; right-click for the curve, **No fade for this instrument**, **The same as the song's fade** or **Reset all individual fades**. While any instrument has its own fade, the song's fade in the section bar is greyed out. The starting fade of the song is drawn at the start of every row.
