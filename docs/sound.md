---
layout: page
title: Transitions, Effects, My sound
---

Three tabs shape how the song sounds as a whole: **Transitions** (how each section hands over to the next), **Effects** (the mix), and **My sound** (the sound you play on the keyboard).

## Transitions tab

<figure class="screen"><img class="for-dark" src="img/transitions-studio.webp" alt="Transitions tab, Studio skin" width="1400" height="778" loading="lazy"><img class="for-light" src="img/transitions-paper.webp" alt="Transitions tab, Paper skin" width="1400" height="778" loading="lazy"><figcaption>How transitions sound on the left; one hand-over per pair of sections on the right.</figcaption></figure>

### How transitions sound

| Setting | Meaning |
|---|---|
| **Transitions** | On or off for the whole song (the same switch as on the Song and Drums tabs) |
| **Style** | The family **Auto** picks from (see below) |
| **Length** | How early the hand-over starts: **One beat**, **Half a bar**, **One bar**, **Two bars** |
| **Intensity** | Makes rolls, sweeps and risers stronger |
| **Riser level** | The volume of the rising noise of the risers and build-ups. **0 %** silences it and keeps the rest of the hand-over |
| **Impact** | A deep thud on the first beat after a build |
| **Starting fade** | How many bars the song rises from silence at the start (**Off** to 16 bars). The same fade is drawn at the start of the section bar |
| **Ending fade** | How many bars the song fades out at the end (**Off** to 16 bars). The same fade is drawn at the end of the section bar |

### Styles

| Style | What Auto picks |
|---|---|
| **Varied** | A bit of everything; a full build-up before the first chorus |
| **Drum fills** | Only the drums: short and long fills, three-times phrases, rolls, clap builds, stutters |
| **Build-ups** | Build-ups, risers, pitch risers, cymbal swells and sweeps; a full build-up before the first chorus |
| **Soft** | No rising noise and no rolls: the sound opens, darkens or echoes, with a short fill now and then |
| **Breaks** | The music stops for a moment: silence, drops, tape stops, half-time bars, an extra beat or bar |
| **Hand drums** | Hand-drum fills, three-times phrases and clap builds |

The style changes only the hand-overs set to **Auto (varies)**. The same **Transitions**, **Style** and **Riser level** are also along the bottom of the [Drums tab](instruments.html#drums-tab).

### Between the sections

One row per hand-over (*2. Verse > Chorus*). **Auto (varies)** picks one from the chosen style. Or choose one yourself:

None, Short fill, Long fill, Three-times phrase, Hand-drum fill, Build-up, Riser, Sweep up, Sweep down, Silence, Drop, Stutter, Echo out, Cymbal swell, Tape stop, Accelerating roll, Clap build, Extra beat of silence, Pitch riser, Downlifter, Half-time bar, Extra bar (drums alone).

**Hear** plays the last two bars of that section and the hand-over.

- The **On** / **Off** button at the start of each row switches that hand-over off (**None**) or back on, with what it had before.
- **All on** and **All off** do the same for every row. **Set every one** gives every hand-over the same transition.
- **Transitions Off** in the left panel silences them all without changing the rows.

The rising noise between two sections (for example from the intro into the verse) is the riser of a **Build-up**, **Riser** or **Pitch riser**. To remove it: set **Riser level** to 0 %, choose the style **Soft**, or switch that row off.

## Effects tab

<figure class="screen"><img class="for-dark" src="img/effects-studio.webp" alt="Effects tab, Studio skin" width="1400" height="778" loading="lazy"><img class="for-light" src="img/effects-paper.webp" alt="Effects tab, Paper skin" width="1400" height="778" loading="lazy"><figcaption>Space and colour of the whole mix, with a short explanation on the right.</figcaption></figure>

These effects work on the whole song. To change one part for a few bars, use the effects on the [Timeline](song.html#effects-on-the-timeline).

| Space | Meaning |
|---|---|
| **Reverb** | Puts the music in a room |
| **Reverb size** | Makes the room bigger |
| **Delay** | Adds echoes to the lead |
| **Chorus** | Widens the chords and the pad |
| **Phaser** | Adds a slow sweep |

| Colour | Meaning |
|---|---|
| **Drive** | Adds warmth, then distortion |
| **Lo-fi** | Makes it gritty, like an old sampler |
| **Tone** | Tilts the whole mix darker or brighter. **Neutral** in the middle |
| **Width** | Makes the mix narrower or wider; 100 % is unchanged |
| **Pump** | Dips the instruments on every kick, the "breathing" of house music |

## My sound tab

<figure class="screen"><img class="for-dark" src="img/mysound-studio.webp" alt="My sound tab, Studio skin" width="1400" height="778" loading="lazy"><img class="for-light" src="img/mysound-paper.webp" alt="My sound tab, Paper skin" width="1400" height="778" loading="lazy"><figcaption>The sound you play, the arpeggiator, and what arrives from the MIDI keyboard.</figcaption></figure>

This is the sound you play on the keyboard, over the song. It is an FM synthesizer in the manner of the classic six-operator instruments.

### Sound you play

| Setting | Meaning |
|---|---|
| *List*, **<**, **>** | The sounds of the current bank. The arrows step through them |
| **Volume** | The volume of what you play |
| **Brightness** | Darker or brighter |
| **Transpose** | Moves what you play up or down, in semitones |
| **Load .syx** | Loads a DX7 sound bank (a `.syx` file) |
| **Factory** | Back to the built-in sounds |
| **Advanced editor** | Shows the panels for designing your own FM sounds (below) |

### Arpeggiator

| Setting | Meaning |
|---|---|
| **Arpeggiator** | On: the notes you hold are played one after another |
| **Direction** | **Up**, **Down**, **Up & down**, **Random** |
| **Speed** | **1/4**, **1/8** or **1/16** notes, in the song's tempo |
| **Octaves** | Over 1 to 3 octaves |

### MIDI keyboard

The last note, the last knob (MIDI controller) and the number of voices playing. Use it to check that your keyboard is connected; to connect its knobs to controls, see [MIDI Learn](window.html#midi-learn).

### Advanced editor

<figure class="screen"><img class="for-dark" src="img/mysound-advanced-studio.webp" alt="My sound tab with the advanced editor, Studio skin" width="1400" height="1305" loading="lazy"><img class="for-light" src="img/mysound-advanced-paper.webp" alt="My sound tab with the advanced editor, Paper skin" width="1400" height="1305" loading="lazy"><figcaption>The advanced editor: algorithm, operator envelope and settings, LFO, pitch envelope.</figcaption></figure>

You do not need it to make music with MusicVisor. It is there for people who design FM sounds.

- **Algorithm** (1 to 32) chooses how the six operators are connected; the drawing shows it. Click a box in the drawing, or **OP 1** to **OP 6**, to edit that operator. **Feedback** feeds an operator back into itself.
- **Operator**: its envelope (four **Rate** and four **Level** values, drawn above), its output **Level**, **Velocity** and **Amp mod** sensitivity, its frequency (**Freq mode** *Ratio* or *Fixed Hz*, **Coarse**, **Fine**, **Detune**) and keyboard scaling (**Rate scale**, **Break point**, **Left/Right depth**, **Left/Right curve**).
- **LFO**: **Wave**, **Speed**, **Delay**, **Pitch depth**, **Amp depth**, **Key sync**, and **Pitch sens**.
- **Pitch envelope**: **Rate 1** to **4** and **Level 1** to **4**.
- **Oscillators**: **Osc key sync**.
