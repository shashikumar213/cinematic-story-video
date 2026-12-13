# Screenwriting, Visual Direction & Film Audio Mixing Reference

## 1. Story Structure & Screenwriting Principles
- **Blake Snyder (*Save the Cat!*):** Open with a vivid thematic *Opening Image*, establish a clear rule/status quo, hit an unmistakable *Catalyst*, build pressure through *Fun & Games* / *Bad Guys Close In*, hit a *False Victory* or *All Is Lost* turn, and deliver a transformed *Final Image*.
- **John Truby (*Anatomy of Story*):** Every scene needs a micro-arc (goal -> obstacle -> power shift -> revelation) plus **symbolic physical props** whose physical change tracks psychological dread (e.g., a sacred wrist thread being tied in warmth -> snapping mid-chase; a smartphone screen clicking ON; a mirror exposing an unseen threat).
- **Robert McKee (*Story*) & The "But / Therefore" Rule:** Never write episodic *"and then"* beats. Connect every scene by causation (*therefore*) or reversal (*but*). If a scene ends in the same emotional state it began, cut or rewrite it.

## 2. Visual Editing & Camera Direction
- **Walter Murch (*In the Blink of an Eye* — Rule of Six):** Prioritize cuts by `Emotion (51%) > Story (23%) > Rhythm (10%) > Eye-trace (5%) > Planarity (5%) > Spatial Continuity (3%)`. Cut right as thoughts or emotions turn.
- ***Every Frame a Painting* (Motivated Camera):** Never move the camera randomly just to fill time. Push in to isolate realization; use subtle Dutch tilt (`±3°–4°`) only for threat or disorientation; follow wide -> medium -> macro cutaway rhythm (`3–5` micro-shots per Act).

## 3. Cinema Audio Mixing Checklist
1. **Clarity Supersedes Realism (Rule of 2.5 Layers):** Never fight speech with busy music + loud SFX. Max active stack = `Voice (1) + Music bed (1) + 1–2 focal SFX`.
2. **The Storyteller Over-BGM Clarity Rule (`yB0egyoshqQ` Verified Benchmarks):**
   - *Why speech drowns in BGM:* Raw Hindi creators often carry `40–53%` energy in `250–550 Hz` mud and only `1.8–4.7%` in `2–4 kHz`. *The Storyteller* holds `21.7%` mud, `11.0%` at `2–4 kHz`, and `3.6%` at `4–8 kHz`, at a deliberate `~116–130 WPM` pace with `1.0–1.5s` pauses.
   - *Music Pocket Carve:* Highpass BGM at `110 Hz` and carve `-5.0 dB` wide bell at `2.65 kHz` (`width=1900 Hz`) so vocals own an unobstructed clarity window.
3. **User-Approved Zero-Reverb Velvet Soft Voice Chain:**
   - **Never add `aecho` / artificial room reverb** to narration (comb-filters and sounds hollow/harsh).
   - Chain (`48 kHz stereo`): `afftdn=nf=-26` → `highpass=f=75,lowpass=f=8800` → `+3.4 dB @ 125 Hz` (warm close chest) → `+1.4 dB @ 240 Hz` (velvet body) → `-1.5 dB @ 360 Hz` (de-mud) → `+1.6 dB @ 2.65 kHz` (articulation) → `-2.6 dB @ 5.6 kHz` (silky anti-harshness rolloff) → `acompressor=threshold=-19dB:ratio=1.85:attack=14:release=150:makeup=1.2` → `loudnorm=I=-15.5:TP=-2.0:LRA=8`.
4. **User Voice Reference & F5-Hindi Cloning Rules:**
   - Bundled dry reference: `../<your-dry-voice-10s.wav>` (`ref_text`: `"शाम के सात बज चुके थे, और पूरे गाँव में अजीब सा सन्नाटा फैल चुका था। तभी, अंधेरे के बीच, किसी ने मेरा नाम पुकारा।"`).
   - Never clone from `>190 WPM` rapid speakers or clips containing music. Generate crisp `8–12` word Devanagari phrases (`nfe_step=24` CPU / `32` Kaggle `T4`), add `-0.4 st` subtle chest weight + `25ms` edge fades, and verify over-BGM intelligibility with `faster-whisper`.
5. **Dynamic Ducking & Dramatic Contrast:** Duck BGM `-23 to -26 dB` during dialogue (`180ms` lookahead, `600ms` release); swell cleanly to `-11 dB` during silent visual reveals. Drop music completely (`silence vacuum`) right before key scares or whispered hooks, and bleed ambient SFX `0.5s` early via J-cuts.
