# Ali episode 11 — MOCK TEST NATIJASI (draft 2026-11-30)

All Uzbek is a draft: **needs a native check**. IELTS facts marked VERIFY must be checked at ielts.org. Ali is fictional; no score promises. This pays off the open loop from ep 10 ("Natija — 11-qismda!") and the running tag "MOCK TEST: 11-QISMDA". Planned post date: day 9 of the rhythm (about 9 Dec, after Ali 10 and T5).

**Badge:** 11-QISM · MOCK TEST
**Frame-0 hook text:** ALI MOCK NATIJASINI OCHDI... 7.0 KUTGAN EDI!
**Length target:** 50-55 s, 1080x1920, 30 fps. Add the school logo watermark (required). No emoji in render.

## Idea
Payoff of the arc: Ali opens his first full mock result expecting 7.0 (his dream from ep 2) and gets **Overall 6.0** (Listening 6.5, Reading 6.0, Writing 5.5, Speaking 6.0; average of the four = 6.0 exactly, so no rounding question). He is crushed. Ustoz reframes it: **a mock is a map, not a verdict.** Honest message: progress is measurable, one mock is not a prediction, no promised score.

## Teaching point (VERIFY at ielts.org)
1. Find the weakest skill (Writing 5.5) and start there.
2. Keep an error log ("xatolar daftari"): write each mistake once and the fix. Ali's log = the four collectible "Ali xatosi" cards from eps 7-10.
3. One fix per skill for the next 14 days, not everything at once.
Nuance: one mock does not predict the real result; conditions, topics and a bad day change scores. Overall = average of four skills (VERIFY rounding rule if you ever show non-exact averages).

## Follow reasons
- Visible arc payoff + next open loop: Ali LOSES the error log, and **Qorbobo** (ep 6 character) has it. Next episode answers "daftar kimda?" and shows Ali's second mock countdown (14 kun).
- Collectible card: "Ali xatosi #11: bitta mock — hukm emas".
- Ending question (two-choice): "Mock'dan keyin nimadan boshlaysiz: ENG ZAIF SKILL yoki ENG KO'P XATO?"

## Scenes
| Time | Scene | Visual (reuse `ScoreReveal`, `ProgressBar`, existing expressions) | Lines |
|---|---|---|---|
| 0-4 | hook | Ali bursts in holding an envelope. Frame-0 text + badge. | l01, l02 |
| 4-12 | open | Ali's dream card "7.0" floats; he opens the result sheet, drumroll. | l03, a01 |
| 12-22 | reveal_score | ScoreReveal slams: L 6.5, R 6.0, W 5.5, S 6.0, OVERALL 6.0. Ali disappointed, then panic. | l04, a02, l05 |
| 22-26 | verdict | Stamp "MOCK = XARITA". Ustoz steps in. | t01 |
| 26-40 | fix | Ustoz at the board: 3 numbered steps. English error-log examples appear as cards. | t02, t03, e01, t04 |
| 40-44 | nuance | Chip: "bitta mock = bashorat emas". | t05 |
| 44-49 | improve | Ali fills the notebook; four old cards (#7-#10) fly in. ProgressBar shows honest progress, no promise. | l06, a03 |
| 49-55 | ending | Two-choice question, follow tap, "ALI BILAN IELTS O'RGAN!"; cliffhanger: notebook vanishes, Qorbobo's beard in a window. | l07, l08 |

## script.json-style lines
```json
{"episode":"ep11","title":"ALI VA IELTS: MOCK TEST NATIJASI","scenes":["hook","open","reveal_score","verdict","fix","nuance","improve","ending"],
"lines":[
{"id":"l01","scene":"hook","voice":"narrator","text":"MANA BU ALI!"},
{"id":"l02","scene":"hook","voice":"narrator","text":"Ali birinchi to‘liq mock testni topshirdi. Bugun natija!"},
{"id":"l03","scene":"open","voice":"narrator","text":"Ali yetti ball kutyapti. Konvertni ochdi..."},
{"id":"a01","scene":"open","voice":"ali","text":"Yetti! Yetti! Albatta yetti!"},
{"id":"l04","scene":"reveal_score","voice":"narrator","text":"Listening olti yarim. Reading olti. Writing besh yarim. Speaking olti."},
{"id":"a02","scene":"reveal_score","voice":"ali","text":"Hammasi olti?! Men yetti kutgandim!"},
{"id":"l05","scene":"reveal_score","voice":"narrator","text":"Umumiy ball: olti."},
{"id":"t01","scene":"verdict","voice":"teacher","text":"Ali, mock hukm emas. U — xarita."},
{"id":"t02","scene":"fix","voice":"teacher","text":"Bir: eng zaif skillni top. Sening Writing'ing besh yarim."},
{"id":"t03","scene":"fix","voice":"teacher","text":"Ikki: xatolar daftarini yarat. Har xatoni bir marta yoz va tuzat."},
{"id":"e01","scene":"fix","voice":"en","lang":"en","text":"Mistake: wrote the sound, not the letters. Fix: spell letter by letter."},
{"id":"t04","scene":"fix","voice":"teacher","text":"Uch: o‘n to‘rt kun, har skillga bitta tuzatish. Hammasini birdan emas."},
{"id":"t05","scene":"nuance","voice":"teacher","text":"Esda tut: bitta mock — bashorat emas. Natija har safar o‘zgarishi mumkin."},
{"id":"l06","scene":"improve","voice":"narrator","text":"Ali daftarga to‘rtta xatosini yozdi: imlo, so‘z soni, very good va jim qolish."},
{"id":"a03","scene":"improve","voice":"ali","text":"Endi har xato — bitta tuzatish!"},
{"id":"l07","scene":"ending","voice":"narrator","text":"Siz mock'dan keyin nimadan boshlaysiz: ENG ZAIF SKILL yoki ENG KO‘P XATO?"},
{"id":"l08","scene":"ending","voice":"narrator","text":"Keyingi qism: Ali daftarini yo‘qotdi! Uni kim olgan? Qorbobo?!"}]}
```
Voice rules: narrator = Javohir clone, Ali = Akmal +4 st, Ustoz = Mirjalol, Qorbobo cameo silent (beard + window thump). English line `voice:"en"` via Piper. Spell "IELTS" as "ayelts" and numerals in words in `tts` fields (as in ep05/ep06). Check each clip with ElevenLabs Scribe (`language_code=uzb`) before building scenes.

## Caption (SERIES.md template)
```
Ali 7.0 kutgan edi... mock natijasi nima bo‘ldi? 😅
Ali birinchi to‘liq mock'ni topshirdi: umumiy 6.0. Birinchi reaksiya — shok!

✅ Eng zaif skillni top (Ali'da Writing)
✅ Xatolar daftarini yarat: har xato bir marta + tuzatish
✅ 14 kun, har skillga bitta tuzatish

Sen-chi? Mock'dan keyin nimadan boshlaysan: ENG ZAIF SKILL yoki ENG KO‘P XATO? Izohlarda yoz 👇
📌 Saqlab qo‘y, mock'dan keyin kerak bo‘ladi.
🔔 Ali bilan IELTS o‘rgan! 12-qismda Ali daftarini yo‘qotadi...

Ali xayoliy qahramon. Natija har kimda har xil. Bitta mock — bashorat emas.
#ielts #ieltsuzbekistan #ieltsmock #alivaielts #ingliztili #ieltstips
```
Pinned first comment idea (heuristic): "12-qism savoli: daftarni kim olgan? Izohda taxmin qil. Follow qiling."

## Matching teacher clip (optional T11, day 10)
Hook: "Mock'dan keyin nima qilish kerak?"
Script: "Mock test topshirdingiz va ball kutganingizdan past? Xafa bo‘lmang. Mock — xarita. Birinchi: eng zaif skillni toping. Ikkinchi: xatolaringizni daftarga yozing, har birini bir marta. Uchinchi: o‘n to‘rt kun, har skillga faqat bitta tuzatish. Hammasini birdan tuzatmoqchi bo‘lmang. Bitta mock sizning real natijangizni aytib bermaydi. Bugun mock xatolaringizdan bittasini daftarga yozing."
Show: whiteboard 3 steps; 2 s Ali ep 11 cutaway; "Bugun: 1 ta xato" end card. End card: "Ali'ning daftari kimda? Follow." VERIFY nothing here is a score claim.

## Production checklist
- Watermark (official logo), no emoji, hook text on frame 0, badge "11-QISM · MOCK TEST".
- Keep Ali's drawing unchanged; reuse expressions: excited, shocked, disappointed, panic, motivated, sheepish.
- Contact-strip QA ±8 frames at each cut; master ≈ -16 LUFS.
- Native-check all Uzbek; keep the "Ali xayoliy qahramon" line in the caption.
