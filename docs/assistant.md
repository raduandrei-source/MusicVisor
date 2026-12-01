---
layout: page
title: AI assistant
---

<div class="note" markdown="1">
**Experimental.** The assistant works, but it has had little testing so far: it was tried with a local model on one computer, not yet with the online services. Its answers can be wrong or incomplete. Everything it does can be taken back with **Ctrl+Z**.
</div>

The assistant changes the song from a sentence you write, in any language: *"make it slower and darker, and put a kalimba on the lead"*. It sends your request to an AI model, the model answers with a list of changes, and MusicVisor makes them. Open it with the **AI Assistant** button in the top bar.

<figure class="screen"><img class="for-dark" src="img/assistant-studio.webp" alt="AI assistant, Studio skin" width="1400" height="778" loading="lazy"><img class="for-light" src="img/assistant-paper.webp" alt="AI assistant, Paper skin" width="1400" height="778" loading="lazy"><figcaption>The service on the left, the conversation on the right.</figcaption></figure>

## Choose a service

| AI service | What you need |
|---|---|
| **Claude (Anthropic)** | An API key from platform.claude.com (*API keys*). The Claude app subscription is a different thing and has no key. Default model: `claude-opus-5-5` |
| **GPT (OpenAI)** | An API key from platform.openai.com (*API keys*). The ChatGPT subscription is a different thing and has no key. Default model: `gpt-5` |
| **Gemini (Google)** | An API key from aistudio.google.com (*Get API key*). Default model: `gemini-2.5-pro` |
| **Local model on this computer** | No key, and nothing leaves the computer. Start Ollama (address ending in `:11434/v1`) or the server of LM Studio (`:1234/v1`), and type the name of a model you have downloaded. Default: `llama3.1` |

1. Choose the **AI service**.
2. Paste your **API key** (or, for a local model, check the **Address**). Change **Model** if you want another one.
3. Press **Save**. The key is stored encrypted for your Windows user (on Linux, in a file in `~/.config/MusicVisor` that only your user can read; see [Limits](limits.html#linux)), and the field is emptied; it then says *a key is saved*. To replace it, paste a new one and press **Save** again.

The online services charge your account for each request.

## Ask

Write what should change in the box at the bottom and press **Enter** (or **Send**). The answer appears in the conversation with what was done, for example:

> I've slowed the tempo down to 95 BPM, changed the scale to Minor to give it a darker mood, and replaced the lead with a Kalimba.
> Done: set_tempo, set_scale, set_instrument

**Not possible:** lists what the model asked for but MusicVisor could not do (a name that does not exist, for instance). A question without a change (*"what key is the song in?"*) gets only an answer.

**Ctrl+Z** takes back everything one answer did, in one step. Each answer that changes something is also kept as a version under **Project › Versions of this song**.

## What it can change

The style, substyle, tempo, key, scale and cycle; a new song, or a variation or a new proposal for one part (in one kind of section or everywhere); the instrument of a part (everywhere or in one kind of section) and the drum kit; mute; the volumes, the mix effects, Variation, Fullness, Swing, the drum weight and the transition intensity; a world rhythm; a studio; the ending fade and its curve; one transition for all hand-overs; the song structure; play and stop.

It does not draw single notes or drum hits, does not edit the FM sounds, and does not add effects on the Timeline.

## How it works: the instructions sent with every request

You do not have to explain MusicVisor to the model. With every request, MusicVisor sends a set of instructions before your words. They say:

- what MusicVisor is (five parts, five kinds of section) and that the model must answer with one JSON object: a short reply for you, **in your language**, and a list of actions;
- the actions it may use (`set_style`, `set_tempo`, `set_instrument`, `variation`, `set_structure`...) and their values, and to change only what you asked for;
- the names it may use: all styles, scales, recorded instruments, synth sounds, drum kits, world rhythms, studios, transitions and fade curves;
- the song as it is now: style, key, scale, cycle, structure, the sound of each part (and which are muted), and the current values of the main controls.

So the model always knows the current song and the exact names MusicVisor understands. If its answer is not JSON, it is shown as plain text and nothing changes.

## What is sent

For the online services: your request and the song's settings (style, instruments, structure, control values). **No audio and no personal data.** With a local model nothing leaves your computer.

## Test results so far

Six requests were tried with a local model (Gemma 4, 26B, through Ollama) on a desktop computer, in English, Romanian and French:

| Request | Result | Time |
|---|---|---|
| *make it slower and darker, and put a kalimba on the lead* | 95 BPM, minor scale, Kalimba on the lead | 44 s |
| *an Indian rhythm in 7, with the tabla, and a long fade at the end* | Rupak (7 beats), tabla sounds, fade 8 bars | 143 s |
| *fă o variație a basului în refren* | a variation of the bass in the chorus; the reply came in Romanian | 31 s |
| *what key is the song in?* | the right answer, no change | 21 s |
| *structure: intro 4, verse 8, chorus 8, chorus 8, outro 4. Then play it.* | the new structure, then playback | 75 s |
| *rends-le plus joyeux et plus rapide, style nu-disco* | major scale, 120 BPM; the reply came in French | 52 s |

The very first request failed: the model was still loading into memory, which took longer than MusicVisor waits (3 minutes), and the message said that nothing answered. The same request worked once the model was loaded. With a local model, start it once before you ask (for Ollama: `ollama run <model>`), or simply send the request again.

The online services (Claude, GPT, Gemini) have not been tested yet.

## If something goes wrong

| Message | What to do |
|---|---|
| *There is no API key for this service yet* | Paste a key and press **Save** |
| *Nothing answered at http://localhost:...* | The local server is not running, or the model is still loading. Start it, wait, and send again |
| *The service could not be reached* | Check the internet connection |
| *(401) ...*, *(403) ...* | The key is wrong or has no access to that model |
| *The model declined this request* | Rephrase the request |
| *Not possible: ...* | The model used a name MusicVisor does not know. Ask again with the name as it appears in the lists |
