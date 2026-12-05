---
layout: page
title: MusicVisor
---

MusicVisor writes whole songs for you. Pick a style, press **Generate**, and you get drums, bass, chords, a melody and a pad, arranged in sections from intro to outro. Then you change what you want, part by part, or play along on a MIDI keyboard.

It is made for people who are not sound designers: everything starts from styles, presets and instruments that already sound right. The detailed sound editor is hidden until you ask for it.

<figure class="screen"><img class="for-dark" src="img/song-studio.webp" alt="MusicVisor, Song tab, Studio skin" width="1400" height="778"><img class="for-light" src="img/song-paper.webp" alt="MusicVisor, Song tab, Paper skin" width="1400" height="778"><figcaption>The Song tab. On the dark theme of this guide the pictures show the Studio skin, on the light theme the Paper skin.</figcaption></figure>

## What you get

- **18 styles**: Nu-Disco, Synthwave, Lo-fi, Techno, Ambient, Melodic House, Deep House, Afro House, Drum and Bass, Hip-Hop, Trap, Reggaeton, Funk, Downtempo, Synth-pop, Dub, Latin, Dubstep. Each has three substyles.
- **Five parts**: Drums, Bass, Chords, Lead and Pad, each on its own tab, plus extra instruments you add on the Timeline.
- **Song structure** in sections (Intro, Verse, Chorus, Bridge, Outro) with 21 kinds of hand-over between them: fills, build-ups, risers, drops, tape stops and more.
- **Rhythm cycles** of 6, 7, 8, 10 or 12 beats, and traditional cycles from India, West Africa and Japan.
- **Recorded instruments** (51, from piano and strings to kalimba, mbira and didgeridoo), **drum kits**, and a built-in **FM synthesizer** that also reads DX7 sound banks (`.syx`).
- **Effects** for the whole mix, and effects that change one part for a few bars on the Timeline.
- **Export** to WAV, FLAC, MP3, OGG or AIFF, with one file per instrument if you want them.
- **[Your own recording](recording.html)** <span class="tag">New in 0.4.0</span>: a song you played or sang without a metronome becomes a row of the Timeline. MusicVisor finds its beats, key, chords and sections and writes an accompaniment that follows it.
- **MIDI keyboard** support with MIDI Learn: connect any knob of your keyboard to any control.
- An **AI assistant** <span class="tag">Experimental</span> that makes changes you describe in your own words.
- **Skins**: Midnight, Studio, Paper, Black Paper, Terminal, Pixel, and your own.

## Install

MusicVisor runs on Windows 10 and 11 (64-bit) and on Linux (64-bit). There is one zip for each; both hold two forms of the same instrument and the folder of sounds.

### Windows

1. Copy the `Sounds` folder to `Documents\MusicVisor\Sounds`. It holds the recorded instruments and drum kits, and both forms of MusicVisor find it there. (The standalone application also finds a `Sounds` folder kept next to it.)
2. **MusicVisor.exe** is the standalone application. Keep it anywhere and start it.
3. **MusicVisor.vst3** is the same instrument inside a music program (a DAW). Copy it to `C:\Program Files\Common Files\VST3`, then let the program scan for plug-ins. Inside a DAW, the program plays and records the music; the window buttons and the sound card settings belong to the host.

The first time you start MusicVisor.exe, Windows may say **Windows protected your PC**, because the program is new to it. Click **More info**, then **Run anyway**.

### Linux

Unzip the download, open a terminal in the folder and run `./install.sh`. For your user only (no administrator password), it copies:

1. the `Sounds` folder to `~/Documents/MusicVisor/Sounds` (your Documents folder, whatever its name in your language), where both forms of MusicVisor find it;
2. **MusicVisor.vst3** to `~/.vst3`, where Linux DAWs (Reaper, Bitwig, Ardour and others) look for VST3 plug-ins;
3. the standalone application **MusicVisor** to `~/.local/bin`, with an entry in your applications menu.

You can also start `./MusicVisor` straight from the unzipped folder: it finds the `Sounds` folder next to it. `./install.sh --uninstall` removes everything again; your songs and settings stay.

It needs glibc 2.35 or newer (Ubuntu 22.04, Linux Mint 21, Debian 12, Fedora 36, Arch, or newer), an X11 or Wayland desktop, and ALSA or JACK (PipeWire systems provide both). See [Limits and problems](limits.html#linux) for MP3 export and the AI keys.

### First start

The first time you start the standalone application, open **Options › Sound card and MIDI keyboard...** and choose your output and, if you have one, your MIDI keyboard. See [The window](window.html#options).

## Your first song in four steps

1. On the **Song** tab, choose a **Style**. The tempo, swing and instruments follow the style.
2. Press **Generate**. A new song is written: every part, every section.
3. Press **Play** (or the space bar). Click a section in the coloured bar at the top to jump there.
4. Not quite right? Press **Generate** again, or open one part's tab and press **New pattern** to rewrite only that part. **Lock** keeps a part you like when you generate again.

When you like it, save it with **Project › Save project as...** (Ctrl+S) and use **Export** to make audio files. Every generated song is also kept automatically under **Project › Earlier generated songs**.

## Where to read next

- [The window](window.html): the top bar, the tabs, the section bar, the keyboard, skins, MIDI Learn and shortcuts.
- [Song and Timeline](song.html): style, key, cycle, structure, and the whole song as rows of instruments with effects.
- [Your own recording](recording.html): play along with a song you recorded yourself, and let MusicVisor accompany it.
- [Drums and instruments](instruments.html): the rhythm pad, each drum's sound, instruments, patterns, and the note grid for writing notes yourself.
- [Transitions, Effects, My sound](sound.html): how sections hand over, the mix effects, and the sound you play on the keys.
- [AI assistant](assistant.html): what it does, which services it uses, what it sends. Experimental.
- [Projects and export](files.html): saving, versions, history, presets, rhythms, export and starting from a recording.
- [Limits and problems](limits.html): what MusicVisor does not do, and what to do when something goes wrong.
- [What's new](changelog.html): the changes in each version.

## Sounds and licences

The recorded instruments and drum kits come from libraries released under **CC0 1.0** (public domain dedication): Versilian Studios Chamber Orchestra 2 CE, the Versilian Community Sample Library, Virtuosity Drums and Karoryfer Growlybass. The synthesizer sounds are made inside MusicVisor. The list is in `Sounds\LICENSES.txt`.
