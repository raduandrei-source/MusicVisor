---
layout: page
title: Your own recording
---

Add a song you played yourself, without a metronome: voice, guitar, piano, harmonium or organ, one file. MusicVisor finds where its beats fall and keeps them even: one steady tempo when that fits your playing, otherwise a tempo that changes slowly, only where you sped up or slowed down. It then finds how many beats make a bar, the key, a chord on every bar and the sections, and writes an accompaniment on them that follows your tempo. You edit the accompaniment like any other song, and **Export** writes the whole piece, your recording included.

Everything is worked out on your computer. Nothing is sent anywhere.

<figure class="screen"><img class="for-dark" src="img/recording-studio.webp" alt="Timeline with the recording row, Studio skin" width="1400" height="1043" loading="lazy"><img class="for-light" src="img/recording-paper.webp" alt="Timeline with the recording row, Paper skin" width="1400" height="1043" loading="lazy"><figcaption>A guitar recording under the accompaniment. The sections and chords come from the recording; the Chords part is muted because the guitar plays them.</figcaption></figure>

## Add your recording

**Project › Your own recording › Add my recording to the song...** and choose the file. MusicVisor reads WAV, MP3, FLAC, AIFF and OGG, and on Windows also M4A and WMA. The recording can be 2 seconds to 20 minutes long.

The recording becomes one more row at the bottom of the [Timeline](song.html#timeline-tab), called **My recording**, and MusicVisor starts listening to it at once (a few seconds for a song of three minutes). The file stays where it is: the project keeps its place. If you move or rename the file later, the row says so and **Find the file...** shows MusicVisor where it is now; the beats and settings are kept.

## What MusicVisor heard

<figure class="screen"><img class="for-dark" src="img/recording-heard-studio.webp" alt="What MusicVisor heard, Studio skin" width="702" height="662" loading="lazy"><img class="for-light" src="img/recording-heard-paper.webp" alt="What MusicVisor heard, Paper skin" width="702" height="662" loading="lazy"><figcaption>The tempo (and how far it moved), the key, the cycle and the sections, with three choices.</figcaption></figure>

| Choice | Meaning |
|---|---|
| **Cycle** | How many beats make a bar: 6 (3/4), 7 (7/8), 8 (4/4), 10 (5/4) or 12 (12/8 or 6/4). The most likely one is first; for 4/4 and 12/8 the second is the same cycle **half a bar later**, for a melody whose lines start in the middle of the bar. If the bars of the accompaniment feel wrong, choose another: the chords and the sections are found again for it |
| **In the recording you play** | The part you play stays silent, so the accompaniment does not double you. **Guitar or piano (the chords)** mutes Chords; **Voice** mutes Lead; **Voice with guitar or piano** mutes Chords and Lead; **Organ or harmonium** mutes Chords and Pad; **Something else** keeps every part |
| **From the recording, use** | **Its key, chords and sections**: the whole accompaniment follows your song. **Its key and chords**: the structure stays as it is. **Only its beats**: the song keeps its notes and follows your tempo (choosing another cycle writes it again) |

If you sing or play a little above or below the usual pitch (A 440), as voices and old recordings often do, the window says by how much, and the accompaniment is tuned to your recording, so the two sound in tune. Without the recording it plays at A 440 again.

**Make the accompaniment** writes a new song in the current style with these choices (with **Only its beats**, the song you have stays). The tempo knob is set to your typical tempo, but the song plays at the speed of your recording. **Ctrl+Z** takes the whole change back in one step.

**Tap the beat instead** is for recordings where the beat is hard to hear (see the next section). When the beat is not clear, the window says so.

To listen again later, for example after you changed the recording, use **Project › Your own recording › Find the beats and chords of my recording...**.

## Tap the beat

Sustained sounds (organ, harmonium, a held voice) and very free playing can hide the beat. Then you show it: **Tap the beat yourself...** in the recording's menu, or **Tap the beat instead** in the window above.

<figure class="screen"><img class="for-dark" src="img/recording-tap-studio.webp" alt="Tap the beat, Studio skin" width="1000" height="481" loading="lazy"><img class="for-light" src="img/recording-tap-paper.webp" alt="Tap the beat, Paper skin" width="1000" height="481" loading="lazy"><figcaption>The recording plays alone; every press of the space bar is one tap.</figcaption></figure>

Your recording plays alone from the start. Press the space bar (or click the window) on every beat, the way you would tap your foot, and press **Enter** or **Done** when you like. At least 8 taps are needed; a minute of taps is enough, MusicVisor follows the rest of the recording on its own. Each tap is moved onto the note it was meant for, so taps a little late or a little early are fine, and a missed tap is filled in. **Esc** or **Cancel** stops without changing anything.

Then MusicVisor finds the cycle, the key, the chords and the sections on your beats, and shows the same window as above.

## The recording row

**M** mutes the recording (you hear only the accompaniment); **S** plays it alone. The small lines under the sound are the beats the song follows; the taller ones start the bars.

Drag the recording left or right to line it up with the song. Right-click it for its menu:

| Item | What it does |
|---|---|
| **Volume** | How loud the recording plays in the song and in the export. MusicVisor evens out its loudness (quiet recordings come up, loud peaks are held down; the file is not changed) and the accompaniment steps back a little while the recording plays, so your playing stays in front |
| **Mute** | The same as **M** |
| **Move it in the song** | 10 ms or 50 ms earlier or later, or one beat earlier or later |
| **Make the song as long as the recording** | Adds or removes bars so the song ends with your recording |
| **Find its beats, chords and sections again...** | Listens again and shows [What MusicVisor heard](#what-musicvisor-heard) |
| **Tap the beat yourself...** | See [Tap the beat](#tap-the-beat) |
| **Back to a steady tempo (the Tempo knob)** | Forgets the beats: the song plays at the tempo knob and the recording starts on bar 1 |
| **Use another recording...**, **Show the file in its folder**, **Remove my recording from the song** | As they say. Removing it leaves the file where it is |

The accompaniment is a normal MusicVisor song: change the style, the sounds, the [chords](instruments.html#note-grid) or the sections, generate a part again, add effects. While the song follows your recording, the transitions that would add a beat or a bar, and the tape stop, become breaks, so the song never leaves your recording behind.

## Export

**Export** writes the song with your recording in it. With **The song and one file per instrument** the recording gets its own file too, named *My recording*. A muted recording is left out.

## When the result is not right

| Problem | What to do |
|---|---|
| The bars start in the wrong place, or there are too many or too few beats in a bar | Choose another **Cycle** in [What MusicVisor heard](#what-musicvisor-heard); if your lines start in the middle of a bar, the same cycle **half a bar later** |
| The accompaniment drifts away from the recording | The beat was not clear: [tap the beat](#tap-the-beat) |
| Everything is a little early or late | Drag the recording, or **Move it in the song** by 10 ms |
| Wrong chords on a few bars | Click the bar twice in the row of chords above the [note grid](instruments.html#note-grid) and choose another chord |
| The sections are not where I sing the chorus | Choose **Its key and chords** and arrange the sections yourself in the section bar |
| My recording is out of tune with the accompaniment | MusicVisor plays in standard tuning (A = 440 Hz). An instrument tuned lower or higher sounds out of tune with it |
