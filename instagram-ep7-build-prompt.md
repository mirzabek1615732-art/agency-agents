# Prompt to paste into your usual Claude chat — build Ali Episode 7

Copy everything inside the fence below into the chat that built episodes 5-6 (it has access to the `remotion` repo).

```
Build "ALI va IELTS" Episode 7 in my remotion repo (mirzabek1615732-art/remotion).

START
- Branch from the Episode 6 branch `claude/friendly-hawking-ewb6b8` (it has the ElevenLabs voice system, Qorbobo and Ep6 audio tooling). Name the new branch e.g. `claude/ali-ep7-spelling`.
- Read `projects/ali-ielts-reel/SERIES.md` and `projects/CLAUDE.md` first and follow them (Ali's drawing never changes, official school logo watermark on every video, no emoji in renders, ElevenLabs only from Ep6 on, never invent voice ids: copy the narrator / Ali (Akmal +4 st) / Ustoz (Mirjalol) voices from ep05/ep06 script.json, Uzbek captions). Update SERIES.md (episode table, Ep7 row, new "Ali xatosi" card component) when done.
- Note: the old rule "animations are a secondary format, 1-2 a month" is SUPERSEDED. New plan: an Ali episode every 2 days, with my own videos in between. Please update `projects/CLAUDE.md` accordingly.
- Folder: `projects/ali-ielts-reel/src/episodes/ep07/` (copy the ep06 structure). Outputs in `projects/ali-ielts-reel/output/` as `ep07_ali_listening2.mp4` + `ep07_thumbnail.png`.

EPISODE
- Badge: "7-QISM · LISTENING". Frame-0 hook text: "TO'G'RI ESHITDI. LEKIN XATO YOZDI?!"
- 50-55 s, 1080x1920, 30 fps. Master about -16 LUFS, true peak <= -1 dBTP.
- Teaching point (honest, no band promises): in Listening, spelling must be correct to get the mark. Names are spelled letter by letter; "double T" means TT; confusable letters G/J and E/I; callback to Ep4 (13 vs 30). Mark nothing as an official rule beyond this.
- Follow reasons (important: views->follows has been weak): (1) named open loop at the end: next episode "Ali essay'ni 190 so'zda tugatdi. Examiner nima deydi?"; (2) small running tag on every episode: "MOCK TEST: 11-QISMDA"; (3) end with a screenshot-able card "ALI XATOSI #7: tovushni yozdi" (build it as a reusable component; the series will have cards #7-#10).
- Scenes (time / visual): hook 0-4 Ali bursts in with headphones, frame-0 text + badge. form 4-12 booking form "Surname: ____", receptionist silhouette speaks. trap 12-22 Ali's paper shows "Witfeld" with a red underline; second name "Pettigrew"; clock ticks. cost 22-27 score ticker "-2", Ali shocked. reveal 27-38 Ustoz at the board; letters W-H-I-T-F-I-E-L-D light up one by one; 2-3 numbered steps with the English example on screen. nuance 38-43 chips G/J, E/I, "13/30 (4-qism)". improve 43-48 Ali spells letter by letter, card "5/5 ism to'g'ri". ending 48-55 two-choice question, comment bubbles, follow-button tap, "ALI BILAN IELTS O'RGAN!", the open-loop card, then the "Ali xatosi #7" card.
- Reveal steps: 1) tovushni emas, harflarni tingla (W-H-I-T-F-I-E-L-D); 2) "double T" = TT (P-E-double T-I-G-R-E-W); 3) taxmin qilma, qayta tingla.

SCRIPT (script.json lines; spell IELTS as "ayelts" and numerals in words in tts fields, as in ep05/ep06; English lines use the Piper en_GB voice with "lang":"en")
{"episode":"ep07","title":"ALI VA IELTS LISTENING: SPELLING TUZOG'I","scenes":["hook","form","trap","cost","reveal","nuance","improve","ending"],
"lines":[
{"id":"l01","scene":"hook","voice":"narrator","text":"Bugun Ali Listening'da hamma ismni to'g'ri eshitdi!"},
{"id":"l02","scene":"hook","voice":"narrator","text":"Lekin ball baribir ketdi. Nega?"},
{"id":"l03","scene":"hook","voice":"narrator","text":"MANA BU ALI!"},
{"id":"l04","scene":"form","voice":"narrator","text":"Ro'yxatga olish formasi. Familiya aytilyapti."},
{"id":"e01","scene":"form","voice":"en","lang":"en","text":"My surname is Whitfield. W, H, I, T, F, I, E, L, D."},
{"id":"a01","scene":"form","voice":"ali","text":"Oson! Vitfild!"},
{"id":"e02","scene":"trap","voice":"en","lang":"en","text":"And the street is Pettigrew. P, E, double T, I, G, R, E, W."},
{"id":"a02","scene":"trap","voice":"ali","text":"Double nima?! Bitta T-mi, ikkita-mi?!"},
{"id":"l05","scene":"trap","voice":"narrator","text":"Ali so'zni emas, ovozni yozdi!"},
{"id":"l06","scene":"cost","voice":"narrator","text":"Ikkita javob xato!"},
{"id":"l07","scene":"cost","voice":"narrator","text":"Imlo xato bo'lsa, javob hisoblanmaydi."},
{"id":"t01","scene":"reveal","voice":"teacher","text":"Ali, ism aytilsa, harf-harf yoz."},
{"id":"t02","scene":"reveal","voice":"teacher","text":"Bir: tovushni emas, harflarni tingla. Ikki: double T degani — ikkita T."},
{"id":"t03","scene":"reveal","voice":"teacher","text":"Uch: taxmin qilma. Qayta tingla."},
{"id":"t04","scene":"nuance","voice":"teacher","text":"G bilan J, E bilan I — ovozi o'xshash. Ehtiyot bo'l!"},
{"id":"l08","scene":"improve","voice":"narrator","text":"Ali mashq qildi: har harfni alohida yozdi."},
{"id":"a03","scene":"improve","voice":"ali","text":"Whitfield! Pettigrew! To'g'ri!"},
{"id":"l09","scene":"improve","voice":"narrator","text":"Beshta ismdan beshtasi to'g'ri!"},
{"id":"l10","scene":"ending","voice":"narrator","text":"Sizga nima qiyinroq: HARFLAR yoki RAQAMLAR?"},
{"id":"l11","scene":"ending","voice":"narrator","text":"Keyingi qism: Ali essay'ni bir yuz to'qson so'zda tugatdi. Examiner nima deydi?"}]}

COLD OPEN (new rule from Ep6 data: half the viewers left in the first ~5 s because Ep6 opened with scene-setting 'Mana bu Ali. Yangi yil yaqinlashdi, kimdir pul, kimdir yangi kiyim...'): the very first spoken line is the problem/conflict (l01-l02 above), NOT 'MANA BU ALI!'. 'MANA BU ALI!' now comes right after the hook line. No slow establishing shot: Ali + frame-0 hook text visible from frame 0 and the first line spoken within ~0.3 s. Keep total length <= 55 s. Add a mid-video 'saqlab qo'y' beat on the numbered-steps card. Put the next-episode teaser right after the lesson, before the follow tap. Update the 'Hook' rule in SERIES.md as a test and note Ep7's 3-s/average retention vs Ep6 in the series notes.

WORKFLOW (per SERIES.md): script.json -> ElevenLabs VO (eleven_v4, Uzbek) -> check each clip with ElevenLabs Scribe (language_code=uzb) -> scenes against word timings -> QA contact strips around every cut (+-8 frames) -> stems/measure -> render -> master -> thumbnail -> caption. Report any line that reads wrongly instead of silently changing the text.

CAPTION (use this)
Ali hamma ismni to'g'ri eshitdi... lekin ball yo'qotdi? 😅
Ali tovushni yozdi, harfni emas… ikkita javob ketdi!

✅ Tovushni emas, harflarni tingla (W-H-I-T-F-I-E-L-D)
✅ "double T" = ikkita T
✅ G/J va E/I'ni taxmin qilma, qayta tingla

Sen-chi? Qaysi biri qiyin: HARFLAR yoki RAQAMLAR? Izohlarda yoz 👇
📌 Saqlab qo'y, imtihondan oldin kerak bo'ladi.
🔔 Ali bilan IELTS o'rgan! 8-qismda Ali essay'da qotib qoladi.

Ali xayoliy qahramon. Natija har kimda har xil.
#ielts #ieltsuzbekistan #ieltslistening #alivaielts #ingliztili #ieltstips

DELIVER: the mp4, thumbnail, final caption, a short list of anything in the Uzbek wording I should check with a native speaker, and push to the branch. Do not post anything.
```

Before posting: native check of the Uzbek, and confirm the spelling facts (UK/US spelling, plural) at ielts.org. Source of the script: `instagram-scripts-batch1.md` (EP 7).
