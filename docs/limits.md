---
layout: page
title: Limits and problems
---

## What MusicVisor does not do

- **It is not a full music studio.** It writes and plays five parts (plus up to six extra instruments) from its own sounds. It does not record audio or vocals, and it does not mix tracks from other programs.
- **It does not copy music.** Starting from a recording takes only the tempo, key, style and drum rhythm; the notes are always newly written.
- **Notes are edited in blocks, not one by one.** You select notes or drum hits and ask for a new proposal, a variation or a deletion, or you play them in with **Record**. There is no pencil for drawing single notes.
- **Sections are 4 or 8 bars long**, at most 12 sections in a song.
- **Rhythm cycles** are 6, 7, 8, 10 or 12 beats per bar, each beat an eighth note.
- **Windows only** (10 and 11, 64-bit), as a standalone application and as a VST3 instrument.
- The **AI assistant** is experimental. See [AI assistant](assistant.html).

## Problems

| Problem | What to do |
|---|---|
| No sound | Standalone: **Options › Sound card and MIDI keyboard...**, choose the output and press Play. In a DAW: check that the MusicVisor track is armed or monitored, and the host's audio settings |
| The keyboard plays, but I hear two sounds | Switch **Local Control** off on your keyboard, so only MusicVisor sounds |
| The keyboard does nothing | **Options › Sound card and MIDI keyboard...**: tick your keyboard under MIDI inputs. The **My sound** tab shows the last note that arrived |
| A knob of my keyboard moves the wrong control | Right-click the control, **Clear MIDI mapping**, then [MIDI Learn](window.html#midi-learn) again |
| Only synth sounds, no recorded instruments | The `Sounds` folder is missing. Copy it to `Documents\MusicVisor\Sounds` (the standalone application also finds it next to `MusicVisor.exe`; the VST3 plug-in only in Documents) |
| "Windows protected your PC" when starting MusicVisor.exe | Click **More info**, then **Run anyway**. Windows shows this for new programs it does not know yet |
| A part is missing from the exported files | It is muted. Press **Unmute all** in the Export window |
| Generate changed a part I wanted to keep | Press **Lock** on that part's tab before you generate. **Ctrl+Z** brings the old song back |
| Changing the key (or scale, or cycle) rewrote my song | These settings write the song again, including locked parts. **Ctrl+Z**, or **Project › Versions of this song** |
| The DAW does not find MusicVisor | Copy `MusicVisor.vst3` to `C:\Program Files\Common Files\VST3` and let the DAW scan for plug-ins again |
| The window is too large or too small | The window can be resized; everything scales. Double-click the top bar (or **F11**) to fill the screen |

## Report a problem

Open an issue on [GitHub](https://github.com/raduandrei-source/MusicVisor/issues). Please write the MusicVisor version, Windows version, standalone or VST3 (and which DAW), and what you did just before the problem. A saved project (`.mvproject`) that shows the problem helps most.
