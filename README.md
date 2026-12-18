# Chinese LevelUp · ຮຽນພາສາຈີນ ສຳລັບຄົນລາວ

A free web app that helps Lao speakers learn Mandarin Chinese from zero up to HSK 6.
It focuses on real-world **listening, speaking and reading** (no handwriting practice).

Live: https://dan16ssd.github.io/chinese-levelup/

## Features
- 🌱 **Step-by-step lessons** (lesson path with a streak): new-word cards → matching → tap word tiles in order to build sentences (from Lao, or listen-only, with extra decoy words) → fill the missing word → listen for meaning → speak. Mistakes come back at the end. Short sentences first
- 🔊 **Every word tile speaks** when tapped and shows its pinyin (taken from the sentence, so tone changes are right); after checking, a word-by-word breakdown shows each tile's pinyin and Lao meaning
- 📝 **Homework for every HSK level**: 332 daily sessions covering every HSK 1–6 word (8–20 new words each), each with listening/reading/tone questions, sentence building, sentence listening, typing and speaking, plus real-world tasks (shadowing, WeChat messages, business scenarios)
- 🚀 **Fastest route guide**: 7 steps, 30/60-minute daily plans and a realistic timeline, linked to the right practice
- ☀️ **Your trade**: 11 scenarios for importing solar panels and building materials from Guangzhou/Foshan (price per watt, inverters & batteries, tiles, steel, Canton Fair, certificates, rail freight to Vientiane, damage claims, exclusive distributorship)
- 💼 **Business track**: 15 real scenarios (suppliers: first contact, MOQ & price, samples, payment terms, quality claims, logistics via the Laos–China railway; meetings; business dinners & toasting; pitching to a CEO; WeChat texting). You play B and answer by typing, choosing or speaking; Lao culture tips
- 👆 **Tap any Chinese word** for pinyin, Lao meaning, audio, its characters and example sentences; **拼** toggle shows pinyin above characters (with real tone changes)
- ⌨️ **Pinyin keyboard trainer** that works like WeChat/phone input (type pinyin → pick the right characters among homophones; also accepts a real Chinese keyboard) + install guide for Android/iPhone/Windows/Mac
- 🎧 **Listen & respond**: audio first with no text — understand, pick a reply, or type what you heard; a second (male) voice and ⚡ native-speed playback
- 🎯 **Adaptive HSK placement test** (HSK 1 → 6) that unlocks the levels you already know
- 🏁 **Level-up exam per level** (20 questions: listening, reading, tones, sentence building, dialogue comprehension); 80% unlocks the next level
- 📚 **The complete HSK 2.0 vocabulary (5,000+ words)** plus 124 real-life sentences, with pinyin, Lao and English
- 🧱 **How to make sentences** course: 11 word-order lessons comparing Lao ↔ Chinese with colour-coded roles, a sentence maker (280 combinations with audio) and practice that targets the typical Lao-order mistake
- 🧩 **Sentence building**: 48 grammar patterns (8 per level) explained in Lao, with 147 tap-to-order exercises
- 💬 **21 real-life conversations (3–4 per level) + 6 reading passages (HSK 4–6)** with comprehension questions
- 🔊 **Consistent native-quality audio**: 5,387 pre-generated MP3s (edge-tts, zh-CN-XiaoxiaoNeural) with 🐢 slow mode; falls back to the device voice
- 🎤 **Speaking check**: speech recognition (Chrome) for characters, plus an **on-device tone-contour check** that draws your pitch curve against the native one
- 📅 **Spaced repetition (SM-2)** with a daily due queue
- 📴 **Offline PWA**: installable; app shell cached, audio cached on use or per level
- 💾 **Backup without accounts**: export/import a progress file or a short sync code
- 🔒 No accounts, no analytics (see the in-app Privacy page)

## Project layout
```
content/            source content (edit these)
  official/         HSK 2.0 word lists (from complete-hsk-vocabulary, MIT)
  curated1.js, 2    hand-written core words + real-life sentences
  lao/              Lao translations for the official words  (汉字|ລາວ|English override|pinyin override)
  patterns.txt      sentence patterns + builder examples per level
  dialogues.txt     dialogues / passages + comprehension questions
  business.txt      business & texting scenarios (B = the learner)
  phrases.txt       must-know texting / business phrases
  review/           lao_review.csv — export for native-speaker review
js/core.js          pure logic (tones, SRS, parsers, pitch tracking) — shared by app, build and tests
js/app.js           the UI
js/data/            GENERATED data files
audio/              GENERATED mp3s (+ texts.tsv manifest)
tools/              build_data.js, gen_audio.py
tests/              node:test unit + data-integrity tests
```

## Develop
```
npm run build      # content/ -> js/data/, audio/texts.tsv, content/review/lao_review.csv
npm run audio      # pip install edge-tts; generates missing MP3s only
python tools/gen_audio.py --dir m --voice zh-CN-YunxiNeural   # male voice for speaker B
npm test
python -m http.server 8000
```
CI (GitHub Actions) checks that generated data is up to date, syntax, and runs the tests.
Bump `VERSION` in `sw.js` when releasing so offline users get the new app shell.

## Known limitations
- **Lao translations need native-speaker review.** They were written without a native reviewer. Use the ⚑ button
  in the app or `content/review/lao_review.csv` to report or fix errors.
- Audio uses Microsoft Edge's online read-aloud voices via the unofficial `edge-tts` tool. Check their terms
  before commercial use. Polyphonic single characters may occasionally use the other reading.
- The tone check compares pitch-contour shape only. It doesn't score consonants or vowels and isn't a certified
  pronunciation assessment. Character checking requires Chrome (which sends audio to Google).
- Tested in desktop Chrome. Real phone and Safari testing is still to do.
