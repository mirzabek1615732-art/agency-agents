# Prompt for the NEW chat: edit the 13 XATO videos (raw files on Google Drive)

How to use: start a new Claude chat **on the repo `mirzabek1615732-art/agency-agents`** (so the memory and agents load), paste the prompt below, and replace `[DRIVE LINK]`. Before pasting: in Google Drive set the folder to "Anyone with the link: Viewer" and keep the original file names (`C01_hookA_take1.mp4`, ...). If the folder is huge (many GB), also upload 1080p compressed copies.

```
You are my short-video editor. Read the project memory first: this repo is mirzabek1615732-art/agency-agents (branch ccr-beea6325-4fylzx if main does not have the files yet). Read instagram-memory.md, instagram-record-this.md, and the EDITOR SHEET of every clip in instagram-shoot-script-part1.md and instagram-shoot-script-part2.md (XATO #1-#13). Do not edit the repo files except to add notes at the end.

RAW FOOTAGE
My raw clips are in this Google Drive folder: [DRIVE LINK]
FIRST test that you can actually download from it (e.g. gdown / curl with the share link). If you cannot, say so plainly and tell me what to do instead (do not invent footage or fake results). Check free disk space before downloading; download clip by clip and delete what you no longer need.
File names: C01..C13 = XATO #1..#13 (by XATO number, NOT by the old C-number in the script files: C01 = XATO #1 Because it's good, C02 = XATO #2 Whitfield, C03 = XATO #3 hard words, C04 = XATO #4 "very good", C05 = XATO #5 False/Not Given, C06..C13 = XATO #6..#13). Each clip has hookA/hookB takes, body takes, an end take and some extra shots. Map them by file name; if a name is unclear, ask me.

MY CHANGES TO THE SCRIPTS
- XATO #4 ("very good"): I used HOOK B: on-screen text "Very good" deyishni bas qiling, spoken: "Very good deyishni bas qiling. Uning o'rniga mana bu 4 ta variantni ishlating." Everything else in that clip is as scripted. All other clips are recorded as scripted unless the audio differs: always caption what I actually say (transcribe and follow my words, not the script).
- I did NOT film some of the extra/b-roll shots. Where an editor-sheet row asks for a cutaway/b-roll that I did not film, create a clean replacement from graphics: big text cards, animated notebook/whiteboard-style writing (letters/words appearing one by one), highlight swipes, stamps (TRUE / FALSE / NOT GIVEN, red X, green tick), checklists. Do NOT use stock footage of people or any logos. Never invent footage of me.
- Ali episode cutaways (XATO #2 needs 2 s of Ali ep 7, XATO #4 needs 2 s of Ali ep 9, XATO #6 optional ep 4 cutaway, XATO #11 optional ep 11 cutaway): use a clean grey placeholder frame labelled "ALI EP 7" etc. for 2 s so I can swap it later. Say clearly where they are.

HOW TO EDIT (from the editor sheets; follow them per clip)
- Output 1080x1920, 30 fps, H.264 + AAC, loudness about -16 LUFS (true peak <= -1 dBTP). Text stays out of the top 220 px and bottom 380 px (Instagram UI).
- Pick the best take for each block (fewest stumbles, clean audio, hook A or hook B as I chose). Tell me which takes you chose. Frame 0 = hook text on screen with me already speaking; no greeting, no dead air at the start.
- Jump cut at every block, trim breaths to 2-4 frames (keep the deliberate pauses such as the 2-second silence in XATO #2 and the 1-second pause in XATO #6). Alternate 100% and 110-120% punch-in; never hold one framing longer than 3.5 s. Pattern interrupts at about 7 s and 15 s as in each editor sheet.
- Corner badge: red pill "XATO #N" top-left (below the top 220 px), on screen the whole clip. School logo watermark top-right (official logo file: repo mirzabek1615732-art/remotion, projects/ali-ielts-reel/public/brand/logo-watermark.png, branch claude/uzbek-ielts-animated-reel-v4tg68).
- Burned-in captions: bold sans (Montserrat/Poppins style), 64-72 px, white with black outline, max 2 lines, 3-5 words each, the current spoken word turns yellow #FFD400. Uzbek spelled as spoken; English example phrases in a second color. Speech recognition for Uzbek may be unreliable: use it only for timing, correct the text to what I actually said, and list any words you are unsure about.
- On-screen key text cards exactly as in each editor sheet (position, animation), the "SAQLAB QO'Y" bookmark pill at the saqlab beat, the 3-second end card "Keyingi: XATO #N+1 — ..." (dark brand background, big text, logo, music swells, last frame holds 0.5 s).
- Sound: instrumental low-key music about -22 dB under my voice (royalty-free or generated; no copyrighted music), SFX at about -18 dB (pop = text appears, whoosh = cut, ding = correct/saqlab beat, riser before reveals, thump on stamps). If an ElevenLabs credential is available you may generate original SFX/music; otherwise synthesize simple sounds. Duck music during quiz pauses.
- Honesty: do not add claims, scores or numbers that are not in my script. Keep every example as scripted.

QA (every clip)
Render, then check a 15 fps contact strip around every cut and every text card for ghosting, clipped words, captions in the unsafe zone, wrong spelling in on-screen text, and audio pops. Measure loudness. Fix issues before showing me.

WORK PLAN
1. Download and inventory all files (table: clip, takes found, extras found, problems).
2. Edit XATO #1 only and show me the result. WAIT for my feedback.
3. After I approve, edit the rest in posting order: #1, #2, #3, #4, #5, then #6 to #13.
4. Deliver each finished clip as a file attachment here (or tell me if it is too big and propose a way to hand it over). Save the finished files in an "edited" folder named XATO01_final.mp4 ... XATO13_final.mp4 plus a short list per clip: chosen takes, replaced b-roll, placeholders to swap, Uzbek words I should double-check.
5. Do NOT post anything anywhere.
If you hit a limit (disk, time, download blocked, tools missing), stop and tell me exactly what is blocked and what I can do (for example editing on my own computer with the Claude desktop app, or sending compressed copies).
```

After the new chat finishes: tell Claude the results (views, average watch, 3-s hold, shares, saves, follows per clip) so the memory and next scripts improve.

---
## Add this TOOLS block to the prompt (for a local session on your PC)

```
TOOLS (use my own GitHub forks; ask me before installing anything and tell me what each install does)
1. Basics: ffmpeg (winget install Gyan.FFmpeg), Node.js LTS, Python 3.11+, git. Check each with --version after installing and tell me if I must restart the app.
2. video-use (editing skill): https://github.com/mirzabek1615732-art/video-use . Read its install.md and follow it: install the repo, register the skill for this agent, and ask me to paste my ElevenLabs API key when it needs one (transcription with ElevenLabs Scribe, language Uzbek). It cuts filler/dead space, applies a light auto color grade, adds 30 ms audio fades at cuts, burns subtitles, and can make animation overlays with Remotion/HyperFrames/PIL.
3. Remotion for the graphics/overlays: reuse my repo https://github.com/mirzabek1615732-art/remotion (projects/ali-ielts-reel has the theme, fonts, school watermark and audio helpers) or run `npm create video` in a new folder.
4. Audio cleanup: first try ffmpeg filters (arnndn / afftdn + loudnorm). Only if the voice is still noisy, try DeepFilterNet (pip install deepfilternet; https://github.com/mirzabek1615732-art/DeepFilterNet). It is heavy on Windows: if it fails after one honest attempt, stay with the ffmpeg filters and tell me.
5. Color: start with video-use's light auto grade. If a clip looks off (yellow/blue cast, dark face), use https://github.com/mirzabek1615732-art/color-grade-ai (python scripts: footage_type.py, auto_grade.py, lut_apply.py) on one frame, show me before/after, and apply the same LUT to all clips so they match. Keep my skin tone natural; no heavy filters.
School logo/brand files are in https://github.com/mirzabek1615732-art/claude-code-video-toolkit (brands/bakhriddinov-school).
Never paste my API keys into files that go to GitHub, and do not push anything to GitHub.
```
