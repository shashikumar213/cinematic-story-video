---
name: cinematic-story-video
description: >-
  End-to-end step-by-step workflow for creating 9:16 (1080x1920) dark thriller or
  storytelling animated mini-movies in Hindi/Hinglish with book-structured scripts,
  emotion-cued dubbing sheets, cinema audio mixing (<music-dir>\), and GSAP/SVG
  multi-shot animation. Activate whenever the user asks to turn a story, script,
  or YouTube video/short into a cinematic animated story video.
---

# Cinematic Story Video Workflow (9:16)

Always execute in **6 gated steps**, pausing for explicit user review and confirmation after Steps 1, 2, 3, and 5 before proceeding.

## Step 1: Source Analysis & Direction Lock
1. If given a YouTube link, extract metadata and subtitles (`yt-dlp` on refreshed PATH) into `D:\video-ai\ai-video-studio\workspace\ref_<id>\`.
2. Audit the raw material for narrative gaps (e.g., encyclopedia exposition vs real character conflict, slow intros without a Cold Open hook).
3. Inspect `<music-dir>\` tracks/SFX and lock preferences via `ask_question`: runtime target (`~2 min` mini-movie vs `~60–90s` short), visual mood, and voiceover method (User recording from Director Sheet [Preferred for clarity/emotion] vs Voice Cloning vs Neural TTS).

## Step 2: Book-Structured Screenplay & Director's Voice Recording Sheet
Apply screenwriting craft from [references/book-craft-and-mixing.md](./references/book-craft-and-mixing.md):
- Enforce **"But / Therefore" (Isliye / Lekin)** causality across every Act—zero episodic *"And then"* jumps.
- Design **3–5 detailed micro-shots per Act** (wide establishing -> tight reaction -> symbolic prop macro cutaway).
- Output `SCRIPT_AND_CUE_SHEET.md` in `D:\video-ai\ai-video-studio\workspace\<project>\` formatted as a **Line-by-Line Director's Dubbing Sheet**:
  - Exact Hindi/Hinglish dialogue
  - Scene Visual context
  - Emotion & Tone Cue (e.g., *Warm smile*, *Urgent panic*, *Low breathless whisper*, `[pause 0.8s]`)
- **Review Gate:** Let the user approve or tweak lines/twists (or send back their recorded voice audio!).

## Step 3: Voice Mastering & Cinema Audio Mix (`build_audio.py`)
1. **Voice Preparation (User-Approved Zero-Reverb Velvet Soft Recipe):**
   - *Mode 1 — User Real Recording (Preferred for fastest + maximum acting emotion):* User records from Step 2 Dubbing Sheet in a quiet room (~125 WPM), then apply the approved Velvet Soft chain (`afftdn=nf=-26`, `highpass=f=75`, `lowpass=f=8800`, `+3.4 dB @ 125 Hz`, `+1.4 dB @ 240 Hz`, `-1.5 dB @ 360 Hz`, `+1.6 dB @ 2.65 kHz`, `-2.6 dB @ 5.6 kHz`, `acompressor=ratio=1.85`, `loudnorm -15.5 LUFS`, **ZERO `aecho`/reverb**).
   - *Mode 2 — Automated User Voice Clone (`SPRINGLab/F5-Hindi-24KHz` / Kaggle `T4`):* Use the bundled dry reference [<your-dry-voice-10s.wav>](./<your-dry-voice-10s.wav>) (`ref_text`: `"शाम के सात बज चुके थे, और पूरे गाँव में अजीब सा सन्नाटा फैल चुका था। तभी, अंधेरे के बीच, किसी ने मेरा नाम पुकारा।"`). **Never** clone from `>190 WPM` speakers or BGM-bleed clips; split lines into `8–12` word clean Devanagari chunks (`nfe_step=24–32`), apply subtle `-0.4 st` chest warmth + Velvet Soft chain + `25ms` edge fades.
2. **Cinema BGM + Foley Mix (48 kHz stereo):**
   - Carve `110 Hz` highpass + `2.65 kHz` (`-5.0 dB`) **Storyteller Vocal Clarity Pocket** on every `<music-dir>\` track and RMS-normalize tracks before `1.5–2.2s` S-curve crossfades.
   - Apply lookahead RMS envelope ducking (`-24 dB` under voice, swelling smoothly to `-11 dB` during `0.8–1.5s` pauses).
   - Place **Silence Vacuum Drops** right before scares/reveals and **J-cut** ambient SFX `0.5s` before visual cuts. Keep ≤ `2.5` active layers (`Voice + 1 BGM + 1–2 focal Foley SFX`).
   - Export `master_audio.mp3`, `voice_only.wav`, and deterministic `scenes_timing.json`, then verify speech intelligibility over BGM via `faster-whisper`.
3. **Review Gate:** Share `master_audio.mp3` (`volumedetect` verified) and wait for user approval.

## Step 4: Multi-Shot `9:16` GSAP + SVG Animation (`1080×1920`)
Build modular files under `workspace\<project>\`: `index.html`, `serve.py`, `snap.mjs`, `render.mjs`, `scenes/engine.js`, `scenes/acts_*.js`, `scenes/choreography.js`.
- Use pure mathematical SVG camera transforms (`syncCam()` setting `translate(tx,ty) scale(z)` on numeric `camState`) so seeking never drifts across bounding boxes.
- Flip characters in-place by scaling `.body` (`svgOrigin: '0 0'`), never `.root`.
- Keep text/UI state transitions declarative (swap element opacity rather than mutating DOM text inside `tl.call()`).
- Include symbolic prop evolution and dedicated macro cutaway micro-shots (`0.9–2.5s`) synced directly to `scenes_timing.json`.

## Step 5: Mandatory Keyframe Visual Inspection (`snap.mjs`)
1. Serve locally and run `node snap.mjs` in the same `BypassSandbox: true` command (always killing `serve.py` in `finally`).
2. Read `preview_sheet.jpg` (`4×4` grid across 16 key beats) directly with `read_file` to catch off-frame flips, character overlap, text clipping, or dead holds, fixing before user review.
3. **Review Gate:** Share `preview_sheet.jpg` with the user for confirmation.

## Step 6: Final `1080×1920 @ 24fps` MP4 Render (`render.mjs`)
1. Pipe headless Chrome PNG frames to FFmpeg (`libx264 -crf 18 -preset medium -pix_fmt yuv420p`) + `master_audio.mp3` (`aac 192k`).
2. Verify output stream dimensions, fps, duration, and size with `ffprobe`, then deliver the clickable MP4 path.
3. Generate `UPLOAD_KIT.md` in the project folder containing: `3` curiosity titles matched to the spoken audio language (`<75` chars), a hook-only `350–650`-char description, `1` pinned comment prompt, `6–8` targeted hashtags, and `15–18` comma-separated YouTube Studio search tags (`<=500` chars, zero typos).
