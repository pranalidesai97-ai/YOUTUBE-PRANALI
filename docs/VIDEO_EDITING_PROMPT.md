# Reusable prompt: edit raw footage in the style of a reference video

## What we built (the basis)

Across two sessions ("YouTube video editing" 1 and 2) Claude turned a 16:27 raw talking-head recording into a finished 11:00 YouTube video, "5 Life Lessons I Wish I Knew Earlier", modelled on an existing YouTube video's editing style. Everything ran locally with free, open tools; nothing was uploaded.

1. **Reference analysis**: pacing, caption style, graphics types, music level and structure were taken from the reference video.
2. **Clean edit**: the raw footage was transcribed with word timings by two speech recognisers. Retakes, false starts, off-camera talk and dead air were removed, and long pauses were tightened (never sped up). Each cut was guarded by voice detection, with tiny fades. The creator decided every borderline cut.
3. **Audio**: noise reduction, de-click, EQ, gentle compression, two-pass loudness normalisation to −16 LUFS / −1.5 dBTP, a stray sound removed, and room tone under cards.
4. **Music and SFX**: original music composed by code (fully owned, no licence risk), ducked under the voice, plus a few soft sound effects. Licences were documented.
5. **Graphics**: lesson title cards, a chapter menu, burned-in captions (Hindi lines in Devanagari), keyword pops, pull-quotes, notes, picture-in-picture, original illustrated B-roll, gentle 106% punch-ins on jump cuts, an elegant opening title overlay while the creator greets viewers, one Subscribe reminder, and an animated end screen with space kept for YouTube's Subscribe element.
6. **Process**: short test clips before every full render; full renders from the original in one generation; versioned masters (v1–v4) that are never overwritten.
7. **QC**: frame count, decode errors, black/frozen frames, loudness, picture and audio sync against the source, and sample-exact audio continuity.
8. **Delivery and YouTube package**: one 1080p MP4, plus parts for mobile editing apps; title, description, chapters, captions SRT and thumbnail options.

The tools from that project are in `tools/` and the decisions in `docs/` of this repository; a new session can reuse them as a starting point.

---

## The prompt (paste into a new Claude Code session on your computer)

Replace the three paths first.

```text
You are my video editor. Edit my raw footage into a finished YouTube video in the editing style of a reference video.

INPUTS
- Raw footage folder: <PATH TO RAW FOOTAGE FOLDER>
- Reference video folder: <PATH TO REFERENCE VIDEO FOLDER>
- Work/output folder: <PATH TO OUTPUT FOLDER>   (create it; put every intermediate and final file here)
Pick up the video files in each folder (if a folder holds several, list them and ask which to use).

GROUND RULES (always, unless I say otherwise)
1. Never modify, overwrite, move or delete my original files. Copy the raw file into the work folder, record its SHA-256, make the copy read-only, and work only from that copy.
2. Never upload my footage, audio or photos anywhere (no cloud services, no GitHub, no websites). Everything runs locally.
3. Do not use paid services, APIs or credits without asking me first.
4. Never speed up or slow down my voice or the playback.
5. Never guess at words you are unsure of in captions: list them with timestamps and ask me.
6. Do not invent names, handles, facts or quotes. Ask me for my name/handle before showing them on screen.
7. Before every full render, make short preview clips (720p) of the parts that changed and wait for my approval.
8. Never overwrite an approved master: every render gets a new versioned filename (v1, v2, ...).
9. Show me decisions that change content (which takes to cut, wording on screen, music choice) before applying them. Keep changes I didn't ask for out of the edit.
10. Keep all code in scripts (Python + ffmpeg) and all decisions in JSON/CSV/Markdown files in the work folder, so every step can be re-run and reproduced. Write a HANDOVER.md that lets a new session continue.

TOOLS
Use free local tools: ffmpeg (built with libass and harfbuzz), Python 3, a local speech recogniser with word timestamps (e.g. faster-whisper; cross-check with a second model such as Parakeet via sherpa-onnx), Silero VAD, numpy/scipy, and headless Chromium/Playwright to render graphics from HTML/SVG. Fonts must be free to use (SIL OFL, e.g. from Google Fonts / @fontsource). Tell me what you need to install before installing it.

STEP 1 – ANALYSE THE REFERENCE VIDEO (then report to me)
Watch/measure the reference and write a short style guide with a contact sheet of stills:
- structure: hook, greeting, intro, chapters/sections, outro, end screen and their timings
- pacing: average shot length, how tightly pauses are cut, jump cuts, punch-ins/zooms
- captions: on or off, font, size, colour, position, words per line, emphasis style
- graphics: title cards, chapter menu, lower thirds, keyword pop-ups, pull-quotes, B-roll, picture-in-picture, transitions, colour palette, fonts
- music: genre and mood, level under the voice, ducking, where it starts/stops; sound effects
- colour/look: grade, framing
Then propose how to apply this style to my footage. Wait for my OK.

STEP 2 – ANALYSE MY RAW FOOTAGE
- Probe it (codec, resolution, frame rate; note if it is variable frame rate) and check audio quality.
- Transcribe with word-level timestamps using two recognisers; flag words where they disagree.
- Find and list, with timestamps and a reason: pre-roll/post-roll, retakes and repeated sentences (keep the best take), false starts, off-camera talk, filler, mistakes, coughs/noises, and every silence/pause.
- Write a cut list (CSV) and an edit plan. Mark borderline cuts as "your call" and ask me about those.

STEP 3 – THE CLEAN EDIT
- Remove everything approved for removal. Tighten pauses longer than ~0.35 s to ~0.20 s inside a sentence and ~0.30 s between sentences (keep a natural breath); never change speed.
- Guard every cut with voice-activity detection so no word is clipped; add ~12 ms audio fades at every cut.
- On the most visible jump cuts add a gentle punch-in (~106%) centred on my face, unless a graphic covers the cut.
- Build an edit decision list (EDL) in JSON that maps output time to source time.

STEP 4 – AUDIO
- Enhance my voice: high-pass ~70 Hz, gentle noise reduction (e.g. afftdn), de-click, light EQ (slight cut ~250 Hz, slight lift ~3.5 kHz), 2:1 compression, and two-pass loudness normalisation to −16 LUFS integrated, −1.5 dBTP.
- Attenuate stray sounds (bells, bumps) without changing timing. Use room tone from the recording to fill gaps under cards.
- Music must be licensed for YouTube. In order of preference: (a) original background music composed locally by code (fully mine, no Content ID risk); (b) a track I download myself from the YouTube Audio Library; (c) another clearly licensed source I approve. Never use copyrighted commercial music. Match the reference's mood. Keep it about 18 dB under the voice, duck it under speech (sidechain), fade in/out, and document the licence of every music and sound-effect file in ASSETS_AND_LICENSES.md.
- Sound effects: few and soft (swish on cards, pop on keyword pop-ups), also original or properly licensed.

STEP 5 – GRAPHICS AND CAPTIONS (match the reference style)
- Burned-in captions matching the reference style (clean verbatim, readable on a phone), plus a separate .srt file. Non-English lines in their native script (e.g. Hindi in Devanagari, rendered with complex text shaping).
- Section/chapter title cards and an optional chapter menu.
- Keyword pop-ups, pull-quotes, notes or picture-in-picture where they help, anchored to the exact spoken words.
- Original B-roll illustrations (drawn in code) only where they support what I'm saying; no stock footage unless I provide it.
- Opening title as an overlay or side panel WHILE I speak (not a full-screen card before my greeting), never covering my face or captions, fading out after a few seconds.
- One tasteful Subscribe reminder early in the video, top corner, clear of my face and captions.
- End screen (15–20 s) with empty spaces sized for YouTube's real clickable elements (Subscribe circle; a video slot only if I have another video). Never fake a thumbnail or imply a video that doesn't exist.
- Use one consistent palette and font pair throughout; keep small text large enough for phones.
- Show me stills of every new graphic before rendering.

STEP 6 – TEST, THEN RENDER
- Render short 720p preview clips of the opening, a typical section, a reminder/graphic moment and the end screen; wait for approval.
- Final render in one generation straight from the original: 1920×1080, constant 30 fps, H.264 High (CRF ~16, preset slow, BT.709), AAC 256 kb/s 48 kHz, +faststart, one complete MP4. Render in chunks if needed and join without re-encoding; keep one continuous audio track (never split and rejoin audio).

STEP 7 – QUALITY CHECK (report the results)
- Frame count and duration match the EDL; no decode errors; no unintended black or frozen frames.
- Loudness −16 LUFS ±0.5, true peak ≤ −1 dBTP, no dropouts.
- Picture and audio in sync with the source at 10+ points (within ±1 frame / a few ms); no audio gaps or overlaps.
- Captions render correctly (including non-Latin scripts) and never collide with graphics.
- Contact sheets of the start, every card, every graphic and the end screen.
- When changing only part of an approved master, prove everything else is unchanged (per-frame checksums, identical audio).

STEP 8 – DELIVERY
- One complete high-quality MP4 in the output folder, plus a 720p preview copy.
- If I need to edit it further in a phone app (e.g. VN), also make two ordinary playable MP4 parts split at a keyframe inside a still card (video stream-copied, each part's audio encoded from the master mix and cut on the exact sample), so they join invisibly.

STEP 9 – YOUTUBE PACKAGE
- Title options, a description in my voice (only what I actually say), chapters/timestamps from the real card times (first at 0:00, each ≥10 s), hashtags, the .srt caption file.
- 3–4 thumbnail options (1280×720 JPEG): ask me for good photos of myself or use the best video frame; big readable text (2–5 words); keep the bottom-right corner clear of text; check readability at phone size.
- Note YouTube rules that affect my choices (e.g. end screens normally need a video or playlist element).

PITFALLS LEARNED BEFORE (avoid them)
- Phone footage is often variable frame rate: convert to constant 30 fps in the render and seek half a frame early so cuts land on the nearest frame.
- Use the ffmpeg `ass` filter with `shaping=complex` for Devanagari/complex scripts; the `subtitles` filter can break them.
- Do not use `-shortest` when muxing; make audio and video exactly the same length instead.
- When splitting video for delivery, use the segment muxer with `-segment_frames` at a keyframe (`-segment_times` can overshoot to the next keyframe), and remember AAC encoder priming/padding can shift audio by ~21 ms if parts are naively joined.
- A graphic overlay must not silently cancel an approved jump-cut punch-in.
- An opening title shown before the greeting feels like a separate intro card: show it during the greeting instead.

Start with Step 1 and report back before editing anything.
```
