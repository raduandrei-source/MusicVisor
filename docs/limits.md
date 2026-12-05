---
layout: page
title: Limits and problems
---

## What MusicVisor does not do

- **It is not a full music studio.** It writes and plays five parts (plus up to six extra instruments) from its own sounds. It does not record audio or vocals. It plays [one recording of your own](recording.html) along with the song, but it does not mix several tracks from other programs.
- **It does not copy music.** Starting from a recording takes only the tempo, key, style and drum rhythm; the notes are always newly written. [Your own recording](recording.html) gives its beats, chords and sections to the accompaniment, never its notes.
- **Single notes are written in the [note grid](instruments.html#note-grid)**, one bar at a time, down to 1/32 and triplets. The drums are written on sixteenths. There is no score view with staff notation.
- **Sections are 4 to 32 bars long** (in steps of 4), at most 128 sections in a song, up to about 15 minutes.
- **Rhythm cycles** are 6, 7, 8, 10 or 12 beats per bar, each beat an eighth note.
- **Windows** (10 and 11, 64-bit) **and Linux** (64-bit x86, glibc 2.35 or newer), as a standalone application and as a VST3 instrument. No macOS, no ARM Linux.
- The **AI assistant** is experimental. See [AI assistant](assistant.html).

## Linux

The Linux version is the same program. What differs:

- **MP3 export** uses the LAME library of your system (`libmp3lame`), which most desktops already have. MusicVisor does not include it. If the Export window says *MP3 (needs the LAME library)*, install it: `sudo apt install libmp3lame0` (Ubuntu, Debian, Mint), `sudo dnf install lame-libs` (Fedora) or `sudo pacman -S lame` (Arch), then start MusicVisor again. The other formats need nothing.
- **AI keys** are kept in `~/.config/MusicVisor`, in files only your user can read (permissions 0600, in a folder only you can open). They are not encrypted, as on Windows, so do not copy that folder to anyone. The assistant reaches the online services through `libcurl`, which is installed almost everywhere.
- **Starting from a recording** reads WAV, MP3, FLAC, AIFF and OGG (not M4A or WMA).
- **Sound**: ALSA or JACK, chosen in **Options › Sound card and MIDI keyboard...**. On PipeWire systems choose the *default* (or *pipewire*) ALSA device, or JACK.
- On Wayland the window runs through XWayland.
- The plug-in finds the sounds only in `~/Documents/MusicVisor/Sounds` (`install.sh` puts them there).

## Problems

| Problem | What to do |
|---|---|
| No sound | Standalone: **Options › Sound card and MIDI keyboard...**, choose the output and press Play. In a DAW: check that the MusicVisor track is armed or monitored, and the host's audio settings |
| The keyboard plays, but I hear two sounds | Switch **Local Control** off on your keyboard, so only MusicVisor sounds |
| The keyboard does nothing | **Options › Sound card and MIDI keyboard...**: tick your keyboard under MIDI inputs. The **My sound** tab shows the last note that arrived |
| A knob of my keyboard moves the wrong control | Right-click the control, **Clear MIDI mapping**, then [MIDI Learn](window.html#midi-learn) again |
| Only synth sounds, no recorded instruments | The `Sounds` folder is missing. Copy it to `Documents\MusicVisor\Sounds` (Linux: `~/Documents/MusicVisor/Sounds`, or run `./install.sh`). The standalone application also finds it next to `MusicVisor.exe`; the VST3 plug-in only in Documents |
| "Windows protected your PC" when starting MusicVisor.exe | Click **More info**, then **Run anyway**. Windows shows this for new programs it does not know yet |
| A part is missing from the exported files | It is muted. Press **Unmute all** in the Export window |
| The accompaniment does not follow my recording | See [When the result is not right](recording.html#when-the-result-is-not-right) |
| Generate changed a part I wanted to keep | Press **Lock** on that part's tab before you generate. **Ctrl+Z** brings the old song back |
| Changing the key (or scale, or cycle) rewrote my song | These settings write the song again, including locked parts. **Ctrl+Z**, or **Project › Versions of this song** |
| The DAW does not find MusicVisor | Copy `MusicVisor.vst3` to `C:\Program Files\Common Files\VST3` (Linux: `~/.vst3`) and let the DAW scan for plug-ins again |
| Linux: `./MusicVisor` says *Permission denied* | The zip was unpacked by a tool that dropped the permissions. Run `chmod +x MusicVisor install.sh` in the folder |
| Linux: MP3 is missing from the export formats | Install the LAME library (see [Linux](#linux)) |
| The window is too large or too small | The window can be resized; everything scales. Double-click the top bar (or **F11**) to fill the screen |

## Report a problem

Open an issue on [GitHub](https://github.com/raduandrei-source/MusicVisor/issues). Please write the MusicVisor version, Windows version (or Linux distribution), standalone or VST3 (and which DAW), and what you did just before the problem. A saved project (`.mvproject`) that shows the problem helps most.
