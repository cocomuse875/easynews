# Demo video script — EasyNews (prepared Dec 1, NOT recorded yet)

Recording is held until the parallel payout-method check comes back. When it
is green: record the screen with Playwright (or a screen recorder), generate
the voiceover with `/opt/hatch/bin/tts speak` (voice avocado_v2:MAI_01,
speed 105 — same as the daily Shorts), assemble with ffmpeg. Target length:
2–4 minutes. Target: ~2 min 45 sec of voiceover (~380 words at ~140 wpm).

## Shot list + voiceover

### 0:00–0:20 — The problem (show a real English news page, then EasyNews)
> "Learning English is hard enough. Reading the news in English is harder.
> One paragraph, ten words you don't know, and you quit. I built EasyNews
> to fix that — real tech news, rewritten in simple English, where every
> word can teach you something."

### 0:20–0:50 — Home page (scroll the four story cards)
> "This is EasyNews. Four real stories from this week. Short sentences.
> One idea each. No account, no key, and it costs nothing. Let me open the
> first one."

### 0:50–1:40 — Story 1, tap-a-word (tap 'tokens', popup, Hear it, Read aloud)
> "DeepSeek is a popular AI chat app in China. Now the app shows how much
> each chat costs. See this word — tokens. Tap it, and you get the Chinese
> meaning right away: 词元. Tap the speaker, and you hear it. Or press
> 'Read this story aloud', and the page reads the whole story while it
> highlights each sentence."

### 1:40–2:10 — Word list (open it, search 'token')
> "Every word in these stories is in the word list — about two hundred
> words, each with a Chinese meaning and a pronunciation guide. Search for
> 'token', and there it is."

### 2:10–2:40 — How it is made + limits (scroll to the About section)
> "How is it made? The stories were rewritten with AI help and checked by
> hand against the real news. The word list was written by hand. And I am
> honest about the limits: there is no live AI in this page, no chatbot,
> and new stories are added by hand. What you see is what it is."

### 2:40–2:55 — Close (back to home)
> "EasyNews: today's tech news, in English you can actually read. Free,
> no account, no key. Thank you."

## Recording notes
- Screen: Playwright script driving the page in Chromium at 1280×720, or a
  screen recorder on the phone layout (390×844) — phone layout shows the
  tap interaction best; use desktop for the home page, phone for the story.
- Voiceover: one TTS pass per section, then cut to the screen recording.
  Measure loudness with loudnorm (target -16 LUFS, true peak ≤ -1.5 dBTP,
  same as the Shorts pipeline).
- Do NOT claim the page has live AI, a chatbot, or a daily feed. The script
  above says exactly what the page does.
