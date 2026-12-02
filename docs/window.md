---
layout: page
title: The window
---

Everything in MusicVisor is in one window: a top bar with the main buttons, a row of tabs, the section bar, the open tab, and a piano keyboard at the bottom. Point at any button for a short explanation.

<figure class="screen"><img class="for-dark" src="img/song-studio.webp" alt="The MusicVisor window, Studio skin" width="1400" height="778" loading="lazy"><img class="for-light" src="img/song-paper.webp" alt="The MusicVisor window, Paper skin" width="1400" height="778" loading="lazy"><figcaption>Top bar, tabs, section bar (the first chorus is selected), the Song tab and the keyboard.</figcaption></figure>

## Top bar

| Button | What it does |
|---|---|
| **Options** | Skins, the sound card and MIDI keyboard settings, and **Open the MusicVisor folder** |
| **Play** | Plays or stops the song (space bar) |
| **Record** | Starts the song and writes what you play on your keyboard into the open instrument, replacing its old notes. With no instrument tab open it records the lead. Shortcut: **R** |
| **Generate** | Writes a new song in the chosen style. Parts that are locked or muted are kept as they are |
| *Style and cycle* | The text after Generate shows the style and the rhythm cycle, for example *Techno - 7 beats: 3 + 2 + 2* |
| **Project** | Undo, versions of this song, saving and opening projects, earlier generated songs, presets and rhythms. See [Projects and export](files.html) |
| **Export** | Saves the song as audio. See [Export](files.html#export) |
| **MIDI Learn** | Connects a knob or slider of your MIDI keyboard to a control. See [MIDI Learn](#midi-learn) |
| **AI Assistant** | Opens the assistant tab, or goes back to Song. See [AI assistant](assistant.html) |

The top of the window is its handle: drag it to move the window, double-click it to fill the screen. The three buttons on the right minimise, fill the screen (or go back to a window, **F11**) and close.

## Tabs

| Tab | What is on it |
|---|---|
| **Song** | Style, key, scale, cycle, tempo, structure and the volume of each part. See [Song](song.html#song-tab) |
| **Timeline** | The whole song as rows, one per instrument, with effect blocks under each row. See [Timeline](song.html#timeline-tab) |
| **Drums** | The kit, the rhythm pad and the sound of each drum. See [Drums](instruments.html#drums-tab) |
| **Bass**, **Chords**, **Lead**, **Pad** | The instrument, its shaping and its notes. See [Instruments](instruments.html#bass-chords-lead-and-pad) |
| **Transitions** | How each section hands over to the next. See [Transitions](sound.html#transitions-tab) |
| **Effects** | Reverb, delay, drive and the other effects of the whole mix. See [Effects](sound.html#effects-tab) |
| **My sound** | The sound you play on the keyboard, the arpeggiator and the FM editor. See [My sound](sound.html#my-sound-tab) |

A right-click on the tab of an instrument (Drums, Bass, Chords, Lead, Pad) opens its instrument menu: variations, new proposals, another instrument for the whole song or for one kind of section.

## Section bar

The coloured bar under the tabs is the whole song: one block per section, coloured by kind (intro, verse, chorus, bridge, outro). Click or drag in it to move the play position. The tabs for the parts show the section that is selected here or on the Song tab, and they say so under the instrument ("Showing the chorus").

The line with two round handles at the end of the bar is the **ending fade** of the song. The left handle is where the fade begins, the right one where the music is silent; both move in whole bars, up to 16 bars from the end. **Right-click** the bar to choose the curve of the fade (**Straight**, **Slow start**, **Fast start**, **Smooth (S-curve)**) or **No fade**. The same length is on the Transitions tab as **Ending fade**. Each instrument can also have its own fade, on its row of the [Timeline](song.html#timeline-tab).

## Keyboard

The piano keyboard at the bottom plays the sound chosen on the **My sound** tab. Click its keys with the mouse, or play your MIDI keyboard. The last notes you played can become the melody of the song (**Use my notes** on the Song tab), and **Record** writes what you play into a part.

If your keyboard also makes its own sound, switch its **Local Control** off, so you hear only MusicVisor.

## Value bars and knobs

Most settings are bars: drag left or right, or point at one and turn the mouse wheel (one notch = 1 % of the range, 0.1 % with **Shift**). **Double-click** resets a control to its default. **Right-click** opens a small menu: **MIDI learn this control**, **Clear MIDI mapping**, **Reset to default**. The round knobs on the Timeline and Drums tabs work the same way.

## MIDI Learn

1. Press **MIDI Learn** in the top bar.
2. Click the control you want to move from your keyboard.
3. Turn the knob or move the slider on your keyboard.

The control now follows that knob. You can also move the knob first and click the control after. Connect as many as you like, then press **MIDI Learn** again to finish. To remove a connection, right-click the control and choose **Clear MIDI mapping**. The **My sound** tab shows the last note and the last knob that arrived, which helps to check that the keyboard is connected.

## Options

- **Skin** chooses how the window looks: **Midnight** (dark blue), **Studio** (dark grey with a warm accent), **Paper** (light greys), **Black Paper** (the night version of Paper), **Terminal** (like code in a terminal) and **Pixel** (blocky, bright colours on black). The skin is kept with the song.
- **Sound card and MIDI keyboard...** (standalone only) chooses the audio output, the buffer size and the MIDI inputs.
- **Open the MusicVisor folder** opens `Documents\MusicVisor`, where your projects, presets, exports and skins are kept.

### Your own skin

A skin is a small text file (JSON) in `Documents\MusicVisor\Skins`. Copy the example below, change the name and the colours, and it appears in **Options › Skin** the next time MusicVisor starts.

```json
{
  "name": "Sunset",
  "font": "",
  "monospace": false,
  "cornerRadius": 10,
  "outline": 1,
  "titlePrefix": "",
  "uppercaseTitles": true,
  "dotGrid": false,
  "colours": {
    "background": "#1b1022", "panel": "#26152f", "control": "#1f1127", "outline": "#4a2a55",
    "text": "#ffe9f3", "textDim": "#c79ab8", "accent": "#ff6f91", "accent2": "#ffc75f",
    "ok": "#7bdcb5", "warning": "#ffc75f"
  }
}
```

## Shortcuts

| Key | What it does |
|---|---|
| **Space** | Play or stop |
| **R** | Record on or off |
| **Ctrl+Z** | Undo the last change (also everything one answer of the assistant did) |
| **Ctrl+S** | Save project as... |
| **Ctrl+O** | Open project... |
| **F11** | Fill the screen, or back to a window |
| **Delete** / **Backspace** | Delete the selected effect (Timeline), the selected hits (Drums) or the selected notes (Bass, Chords, Lead, Pad) |
