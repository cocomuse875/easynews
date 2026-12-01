# Devpost submission text — DRAFT (not submitted)

Project name: **EasyNews — Tech news in simple English**
Demo link: (GitHub Pages URL — add after the repo is published)
Repo: (GitHub repo URL — add after the repo is created)
Video: demo.mp4 in this repo (2 min 26 sec, 1280×720, recorded 2026-12-01, real screen recording + voiceover) — host it and paste the URL into Devpost's video field (recommended, not strictly required; a live demo link is also provided).

## The problem

Millions of people in China are learning English, but real English news is
too hard: long sentences, rare words, idioms. Learners either read news in
Chinese and learn nothing, or open English news, meet ten unknown words in
one paragraph, and quit. Existing "graded news" sites are mostly paywalled,
use American or British news a learner does not care about, and never explain
a word in Chinese.

## The solution

EasyNews is a single static web page. It takes real tech news from the last
few days and rewrites it in simple English — short sentences, one idea each,
common words first — and lets the reader tap any word to see its Chinese
meaning and hear how it sounds. Four stories are live in the demo:

1. Your AI chat now shows its price (DeepSeek token costs)
2. A car that drives itself: hands off, eyes off (Aito L3)
3. A robot goes to work in a factory (UBTECH Walker S3)
4. Three astronauts come home (Shenzhou-23)

Each story ends with "Why it matters" in plain words. A 206-word dictionary
covers every word used in the stories, and a read-aloud button reads any
story with the browser's built-in speech. No account, no key, no cost, and
the page works offline after the first load.

## How AI is used (and what it is not)

- AI assistance (Muse) was used to rewrite the four stories into simple
  English, following eight written simplification rules (short sentences, one
  idea each, common words first, no idioms, nothing invented). Every rewrite
  was checked by hand against the source news briefs.
- The dictionary was written by hand, word by word, for the words actually
  used in the stories.
- Pronunciation uses the browser's built-in Web Speech API — no AI model
  call, no API key, no data leaves the device.
- There is deliberately NO live AI in the page: no chatbot, no model call,
  no fake "AI is reading your mind" claim. The page itself states its limits
  ("only four stories, added by hand, not a live feed").

## Responsible use

- Facts come from real, dated news briefs (Nov 29 – Dec 1, 2026); every
  story lists its source and date, and the simplification rules are public
  in the repo (`stories.md`).
- Nothing is invented for effect: if the source brief does not say it, the
  story does not say it.
- The target user is an adult learner; the content is news, not ads, and
  the page collects no data at all — no analytics, no tracking, no account.
- The beginner track fits: this project was built entirely by a first-time
  hackathon participant.

## What's next (if time allows)

More stories (one per day, by hand), a "today's new words" review mode, and
a second language pair (English → other languages) using the same rewrite
rules.
