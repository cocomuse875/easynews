# EasyNews — Tech news in simple English

SLAY HACKS 2026 entry (Devpost global AI hackathon).
A simple-English news reader for English learners: daily tech news rewritten
in simple English; tap any word for its Chinese meaning and pronunciation.

## What it is

- `index.html` — the whole app. One static page, no build step, no server.
- `words.js` — hand-written dictionary: 206 words actually used in the four
  stories, each with part of speech, Chinese meaning, and a rough
  pronunciation guide.
- `stories.md` — the four stories in plain text, plus the documented
  simplification rules and the source of every fact.
- `assets/` — screenshots (desktop home, story + word popup, phone view,
  word list).

## How it works

- Open `index.html` in any browser. No account, no key, no network needed
  after the first load (there are no external requests at all).
- Tap any word in a story: a popup shows its Chinese meaning and how to say
  it. Tap 🔊 to hear it, or "Read this story aloud" to hear the whole story.
- Pronunciation uses the browser's own Web Speech API (`speechSynthesis`) —
  free, built into the browser, no API key, no data sent anywhere.
- People's names show a short note ("this is a person's name") instead of a
  dictionary entry. Words not in the list say so honestly.

## How the stories were made (honest version)

The four stories are real news items from Nov 29 – Dec 1, 2026, taken from
the author's daily news briefs (`风向记录`):

1. DeepSeek shows the cost of each chat (Nov 29)
2. Aito's L3 self-driving system — "hands off, eyes off" (Nov 29)
3. UBTECH's Walker S3 robot goes to work in a factory (Nov 30)
4. Shenzhou-23 returns; first foreign astronaut flies with China (Dec 1)

The rewrites were done with AI assistance (Muse) and checked by hand against
the source briefs. The simplification rules are written down in `stories.md`:
short sentences (mostly under 15 words), one idea per sentence, common words
first, no idioms, nothing invented. The dictionary was written by hand.

What the page does NOT do: it is not a live AI. There is no model running in
the page, no live feed, and no new stories appear on their own. New stories
are added by hand. The page says this on the page itself, under
"How this page is made".

## Verified

Tested 2026-12-01 with Playwright + headless Chromium (desktop 1280×900 and
phone 390×844): 13/13 checks passed — 4 story cards render, tap-a-word popup
shows the Chinese meaning, name fallback works, read-aloud button toggles and
highlights the sentence being read, word-list search works, no JS errors.
See `assets/` for the screenshots.

## To put it online (user step — no GitHub write access on this machine)

1. Create a public repo on GitHub, e.g. `easynews`.
2. Upload `index.html`, `words.js`, `stories.md`, `README.md` (and `assets/`).
3. Settings → Pages → deploy from the `main` branch, root folder.
4. The demo link is `https://<username>.github.io/easynews/`.

## Cost

$0. No key, no account, no paid service anywhere in the demo.
