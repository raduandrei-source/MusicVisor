---
layout: page
title: Projects and export
---

The **Project** button in the top bar holds everything about keeping and finding songs: undo, versions, projects, earlier generated songs, presets and rhythms. The **Export** button makes audio files.

## The Project menu

| Item | What it does |
|---|---|
| **Undo the last change** (Ctrl+Z) | Takes back the last change: a generated song, a variation, an edit, one answer of the assistant |
| **Save project as...** (Ctrl+S) | Saves the whole song in a `.mvproject` file, by default in `Documents\MusicVisor\Projects` |
| **Open project...** (Ctrl+O) | Opens a `.mvproject` (or a `.mvpreset`) file |
| **Versions of this song** | Every generated song and every variation of this session, newest first. Click one to go back to it |
| **Make a variation of the whole song** | The same song, a little different. Locked and muted parts stay as they are |
| **Earlier generated songs** | The last 40 songs made with **Generate**, kept automatically. Each one can be opened as it was (**Open**) or as a variation (**Open a variation of it**) |
| **Save song preset...** / **Load song preset** | A song (style, sounds, effects and notes) kept in a list of your own, in `Documents\MusicVisor\Presets` |
| **Save rhythm...** / **Load rhythm into the chorus** | The drum pattern of the selected section (here the chorus), in `Documents\MusicVisor\Rhythms` |
| **Your own recording** | **Add my recording to the song...**, **Find the beats and chords of my recording...**, **Remove my recording from the song**. See [Your own recording](recording.html) |
| **Take tempo, key and drum rhythm from an audio file...** | See [Start from a recording](#start-from-a-recording) |
| **Open the presets folder** | Opens `Documents\MusicVisor\Presets` |

A project and a song preset hold the same song; the difference is where they are kept. Save the songs you work on as projects; use song presets as starting points you load often.

## Export

**Export** opens a small window:

| Field | Choices |
|---|---|
| **File name** | By default *MusicVisor* with the date and time |
| **Format** | **WAV, 24 bit** (best quality, large), **WAV, 16 bit** (CD quality), **FLAC** (lossless, smaller than WAV), **MP3** (small, plays everywhere), **OGG Vorbis** (small, open format), **AIFF, 24 bit** (for Mac programs) |
| **MP3 quality** | 128, 192, 256 or 320 kbps (used only for MP3) |
| **Files** | **The song and one file per instrument**, or **Only the song** |

**Save** writes the files to the folder shown in the window, by default `Documents\MusicVisor\Exports`; **Change folder...** picks another one. With one file per instrument you get the song plus one file for each part, named after it (for example *MusicVisor 2026-12-01 0945 Bass.wav*), ready to mix in another program.

Muted parts are left out of the files, and the window says which ones. **Unmute all** puts them back before you save.

The window remembers the format, the quality and the choice of files.

## Start from a recording

**Project › Take tempo, key and drum rhythm from an audio file...** reads a recording (WAV, MP3, FLAC, AIFF, OGG, M4A or WMA; on Linux WAV, MP3, FLAC, AIFF or OGG) and sets:

- the **tempo** and the swing,
- the **key** (major or minor),
- the **closest style**,
- the **kick, snare and hat rhythm**, copied to the verse and the chorus. The drums are then locked, so **Generate** keeps them.

A short report says what was found. Everything else is newly written: nothing is copied from the recording itself.

To play along with a song you recorded yourself, and keep it in the song, use [Your own recording](recording.html) instead.

## Where things are kept

All in `Documents\MusicVisor` (on Linux `~/Documents/MusicVisor`; **Options › Open the MusicVisor folder**):

| Folder | What is in it |
|---|---|
| `Projects` | Your projects (`.mvproject`) |
| `Presets` | Song presets (`.mvpreset`) |
| `Rhythms` | Saved drum patterns (`.mvrhythm`) |
| `History` | The songs made with Generate, kept automatically |
| `Exports` | Exported audio files |
| `Instruments` | Instruments you saved with **Save as instrument** |
| `Studios` | Studios you saved with **Save studio as...** |
| `Skins` | Your own skins (`.json`) |
| `Assistant` | The assistant's settings and the encrypted keys (on Linux the keys are kept in `~/.config/MusicVisor` instead: see [Limits](limits.html#linux)) |
| `Sounds` | The sound library (recorded instruments and drum kits). The VST3 plug-in finds it only here |
