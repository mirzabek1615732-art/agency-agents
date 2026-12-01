# FULL editing prompt for a LOCAL Claude session on your PC (Claude desktop app)

## Folder layout (make this once, then start the Local session in "XATO edit")
```
XATO edit\
   raw\      <- your 13 recorded videos (C01_hookA_take1.mp4 ...)
   notes\    <- the unzipped project notes (agency-agents, branch ccr-beea6325-4fylzx)
   tools\    <- editing tools (Claude downloads them here, or you do with GitHub Desktop)
   edited\   <- Claude puts the finished videos here
```

## How to add things to those folders (no terminal)
**Videos:** copy from the phone with a USB cable (File transfer mode) or download from Google Drive into `raw`.

**Project notes (`notes`):** open https://github.com/mirzabek1615732-art/agency-agents/tree/ccr-beea6325-4fylzx , click **Code -> Download ZIP**, unzip, rename the folder to `notes`, put it inside "XATO edit".

**Tools (`tools`) - two easy ways:**
1. *Let Claude do it* (the prompt below says so). Claude runs `git clone` into `tools` and asks you to approve each step.
2. *GitHub Desktop (a normal app with buttons):* install it from desktop.github.com, sign in, **File -> Clone repository -> URL tab**, paste a repo URL, set **Local path** to `XATO edit\tools\<repo name>`, click **Clone**. Do this once per repo URL in the list below. (Or on a repo page: **Code -> Download ZIP**, unzip into `tools`.) Downloading only puts the files on your PC; Claude still has to install and test them.

**Repos for the `tools` folder**
- https://github.com/mirzabek1615732-art/video-use (main editing skill: filler/dead-space cuts, light auto color grade, audio fades, subtitles, overlays)
- https://github.com/mirzabek1615732-art/remotion (graphics/animations; your Ali theme, fonts, school watermark)
- https://github.com/mirzabek1615732-art/color-grade-ai (frame analysis -> correction LUT; only if a clip looks off)
- https://github.com/mirzabek1615732-art/DeepFilterNet (voice noise removal; only if the sound is noisy; heavy on Windows)
- https://github.com/mirzabek1615732-art/claude-code-video-toolkit (school brand assets in brands/bakhriddinov-school)
- https://github.com/KyaniteLabs/kinocut (safe FFmpeg tools with quality checks: black frames, silence, loudness; never overwrites your raw files)
- https://github.com/MakeMyClip/editor (cuts repeated takes, "cut check" flags clipped words, local captions)
- https://github.com/AndersonAdelino/skills (cut-silence skill: offline silence and filler removal, loudness normalisation)
Too many overlapping tools make editing messy: the prompt uses **video-use + remotion + kinocut** as the core and the others only when needed.

---

## THE PROMPT (copy everything in the box)
```
You are my short-video editor. Work only inside this folder ("XATO edit"): raw\ = my recorded clips, notes\ = project notes, tools\ = editing tools, edited\ = where you save finished videos. Never overwrite or delete anything in raw\ (copy first). Do not post or upload anything anywhere. Do not push anything to GitHub. Ask me before installing anything and tell me in one line what each install does.

1) READ THE NOTES
Read notes\instagram-memory.md, notes\instagram-record-this.md and the EDITOR SHEET of every clip in notes\instagram-shoot-script-part1.md and notes\instagram-shoot-script-part2.md (XATO #1-#13). If notes\ is missing, clone https://github.com/mirzabek1615732-art/agency-agents (branch ccr-beea6325-4fylzx) into notes\ (install git first if needed).

2) FILES
File names use the XATO number: C01..C13 = XATO #1..#13 (NOT the older C-numbers inside the script files). Each clip has hookA/hookB takes, body takes, an end take and extra shots. Make an inventory table (clip, takes, extras, problems). If a name is unclear, ask me.

3) MY CHANGES
- XATO #4 ("very good"): I used HOOK B: on-screen "Very good" deyishni bas qiling; spoken "Very good deyishni bas qiling. Uning o'rniga mana bu 4 ta variantni ishlating." Everything else as scripted. Always caption what I actually say (transcribe and follow my words, not the script).
- I did NOT film some extra/b-roll shots. Where an editor-sheet row needs a cutaway I did not film, make a clean replacement from graphics: big text cards, animated notebook/whiteboard-style writing, highlight swipes, stamps (TRUE / FALSE / NOT GIVEN, red X, green tick), checklists. No stock footage of people, no logos, never fake footage of me.
- Ali cutaways (XATO #2 needs 2 s of Ali ep 7, XATO #4 needs 2 s of Ali ep 9, optional ep 4 in #6, ep 11 in #11): use a clean grey placeholder frame labelled "ALI EP 7" etc. for 2 s so I can swap it later. List them.

4) TOOLS (core: video-use + remotion + kinocut)
a) Basics: ffmpeg (winget install Gyan.FFmpeg), Node.js LTS, Python 3.11+, git, uv (winget install astral-sh.uv). Verify with --version; tell me if I must restart the app.
b) video-use: tools\video-use (clone https://github.com/mirzabek1615732-art/video-use if missing). Read its install.md and follow it: register the skill for this agent and ask me to paste my ElevenLabs API key when it needs one (Scribe transcription, language Uzbek). Keep the key in a local .env only, never in notes\ or anywhere that goes to GitHub.
c) remotion: use https://github.com/mirzabek1615732-art/remotion (projects/ali-ielts-reel has theme.ts colours navy #111827 / blue #2563EB / yellow #FACC15, Montserrat 900, the school watermark in public/brand/logo-watermark.png, audio helpers) for overlays, stamps, cards, caption animation. The official school logo is also in https://github.com/mirzabek1615732-art/claude-code-video-toolkit (brands/bakhriddinov-school).
d) kinocut: claude mcp add --scope user kinocut -- uvx --from kinocut==2.2.0 kino --mcp (then kino doctor). Use it for safe FFmpeg operations and its quality checks (black frames, silence, loudness).
e) Only if needed: MakeMyClip editor (npx skills add MakeMyClip/editor) for removing repeated takes and its "cut check" (flags cuts that may clip a word); cut-silence skill from https://github.com/AndersonAdelino/skills for offline silence/filler cleanup and loudness; DeepFilterNet (https://github.com/mirzabek1615732-art/DeepFilterNet) ONLY if the voice is still noisy after ffmpeg filters (arnndn / afftdn + loudnorm) - it is heavy on Windows; if it fails after one honest attempt, stay with ffmpeg and tell me; color-grade-ai (https://github.com/mirzabek1615732-art/color-grade-ai: footage_type.py, auto_grade.py, lut_apply.py) ONLY if a clip has a color cast or a dark face: fit one LUT on a frame, show me before/after, then apply the SAME LUT to all clips. Natural skin tone, no heavy filters.

5) HOW TO EDIT (per the editor sheets)
- FIRST-SECOND RULE (XATO #1 lost 50% of viewers in 2 s, skip rate 63%): frame 0 shows the HOOK TEXT itself (big, 2 lines, centre), NEVER a generic title like 'IELTS'; open at 120% punch-in so my face fills the frame; in the first second show the conflict visually (the wrong answer with a red X, the wrong word crossed out); my first word is spoken on frame 0. Make the cover/thumbnail the hook text too.
- OPENINGS for XATO #2-#5 (voice already recorded, so change only on-screen text, order and visuals; keep my words):
  * #2 Whitfield: start on the challenge. Frame 0 text: "BU FAMILIYANI YOZING" + blank slots "W _ _ _ _ _ _ _ _"; spoken hook line on frame 0. Letters fill in only later (payoff).
  * #3 hard words: start on the choice. Frame 0: two sentences A "The policy is good." / B "The policy is beneficial." + "QAYSI BIRI YAXSHIROQ?" (if B2/B3 audio fits, open on it and put the hook line second).
  * #4 very good: my hook is a command ("Very good deyishni bas qiling..."), so make the TEXT a promise of a list: frame 0 "'VERY GOOD' O'RNIGA 4 TA SO'Z" with "1/4" counter and "very good" crossed out in red; reveal pairs one by one.
  * #5 False/Not Given: start as a quiz. Frame 0: passage line "The museum opens at nine." + statement "It opens at ten." + "TRUE / FALSE / NOT GIVEN? 3 SONIYA"; answer stamp comes after.
  * All: text panel on a semi-dark band so the busy certificate wall / IELTS poster behind me does not compete; keep text clear of the top UI; 120% punch-in + text slam + SFX in the first second.
- Output 1080x1920, 30 fps, H.264 + AAC, about -16 LUFS, true peak <= -1 dBTP. Text outside the top 220 px and bottom 380 px.
- Pick the best take for each block (fewest stumbles, cleanest audio; hook A or B as I recorded). Tell me which takes you chose. Frame 0 = hook text on screen with me already speaking; no greeting, no dead air.
- Jump cut at every block, trim breaths to 2-4 frames (KEEP deliberate pauses: the 2 s silence in XATO #2, the 1 s pause in XATO #6). Alternate 100% and 110-120% punch-in; never hold one framing longer than 3.5 s. Pattern interrupts at ~7 s and ~15 s per the sheets. 30 ms audio fades at every cut.
- Corner badge: red pill "XATO #N" top-left (below the top 220 px), whole clip. School logo watermark top-right.
- Burned-in captions: bold sans (Montserrat/Poppins style), 64-72 px, white with black outline, max 2 lines, 3-5 words each, current spoken word yellow #FFD400. Uzbek spelled as spoken; English phrases in a second colour. Uzbek speech recognition may be wrong: use it for timing, correct the text to what I said, and list the words you are unsure of.
- On-screen key text cards exactly as in each editor sheet; the "SAQLAB QO'Y" bookmark pill at the saqlab beat; 3 s end card "Keyingi: XATO #N+1 - ..." (dark brand background, big text, logo, music swells, last frame holds 0.5 s).
- Sound: instrumental low-key music about -22 dB under my voice (royalty-free or generated; no copyrighted music), SFX about -18 dB (pop = text appears, whoosh = cut, ding = correct / saqlab, riser before reveals, thump on stamps). Duck music during quiz pauses. Clean the voice first with ffmpeg filters.
- Honesty: add no claims, scores or numbers that are not in my script.

6) QA (every clip, before showing me)
Render, then check a 15 fps contact strip around every cut and text card (ghosting, clipped words, captions in the unsafe zone, spelling in on-screen text), listen for pops, measure loudness (kinocut / ffmpeg). Fix problems first. Compare with the previous clip so the series looks consistent.

7) WORK PLAN
1. Install/verify tools, inventory files. Show me the table.
2. Edit XATO #1 only. Save to edited\XATO01_final.mp4 and show me. WAIT for my feedback.
3. After approval, do #2-#5, then #6-#13, one at a time in posting order, saving edited\XATOnn_final.mp4.
4. For each clip, a short list: chosen takes, replaced b-roll, placeholders to swap, Uzbek words I should double-check.
If something is blocked (disk, time, tool fails, no key), stop and tell me exactly what and what I can do. After I post, I will send you views, average watch time, shares, saves and follows per clip.
```

## Quality tips that help most (in order)
1. **Clean audio first** (voice is 70% of quality): ffmpeg filters, loudness -16 LUFS.
2. **Tight cuts + 30 ms fades**: no pops, no dead air.
3. **Readable captions**: big, 2 lines, yellow current word, inside the safe zone.
4. **Consistent look** across all 13 clips (same grade, badge, fonts, end card).
5. **Check every cut** with contact strips before you post.
