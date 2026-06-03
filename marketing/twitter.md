# Twitter / X — launch options

Three variants from low-key to thread-style. Pick one. Attach `docs/demo.svg` (Twitter renders SVG; if rejected, screenshot it).

---

## Option A — single tweet (low-key, ghostmode)

> Got tired of typing prompts into Claude Code, so I built a voice skill for it.
>
> Speak → it types. Say "go" → it submits.
>
> Runs 100% locally with faster-whisper. It also learns the words you actually use, so it gets better the more you talk to it.
>
> github.com/jayu1023/voice-prompt-skill

**Char count**: 270 (fits)
**Vibe**: builder-to-builder, no exclamation points

---

## Option B — single tweet (punchier)

> I taught Claude Code to listen.
>
> 🎙 speak your prompt
> ⌨️ it types as you talk
> 🚀 say "go" — it hits enter
> 🧠 learns your jargon over time
> 🔒 100% local (faster-whisper, no API)
>
> mac / linux / win → github.com/jayu1023/voice-prompt-skill

**Char count**: 244

---

## Option C — thread (best reach, ~5 tweets)

**Tweet 1 (hook)**:
> Built a voice input skill for Claude Code last weekend.
>
> Speak → it types. Say "go" → it submits.
> 100% local. Learns your jargon over time.
>
> Demo + repo 👇

**Tweet 2 (the why)**:
> The thing that broke me: typing the same library names and function calls over and over while pair-programming with Claude.
>
> Voice was always the answer. But cloud STT means latency + my code chatter going to someone's server. No thanks.

**Tweet 3 (the how)**:
> Stack:
> • faster-whisper (CTranslate2, no torch, ~5× faster than openai-whisper)
> • sounddevice for mic capture
> • osascript / xdotool / pyautogui to inject keystrokes per OS
> • ~330 lines of Python total

**Tweet 4 (the learning loop)**:
> The fun part: every prompt you submit gets fed back to Whisper as `initial_prompt` next round. So if it mishears "useLayoutEffect" once and you correct + submit, it never makes that mistake again. Vocabulary file is editable. Learner is toggleable on/off by voice.

**Tweet 5 (CTA)**:
> Code, install instructions, animated demo → github.com/jayu1023/voice-prompt-skill
>
> Also opened a PR to anthropics/skills so it might land in the official registry: https://github.com/anthropics/skills/pull/1256
>
> Feedback welcome.

---

## Hashtags (use sparingly, mid-tweet not end)

`#ClaudeCode` `#AI` `#OpenSource` — avoid more than 2.

## Reply hooks for engagement

When people reply asking "does it work offline?" / "what about accents?":
> Yep — Whisper model lives on your disk, never hits the network after first download.
>
> For accents: the learner uses your accepted prompts as bias context, so it adapts to how *you* actually pronounce things. Add unusual terms manually to `state/vocab.txt` for a head start.

## Quote-tweet bait

If anyone from Anthropic / a known Claude Code user retweets:
> Means a lot — the PR to anthropics/skills is live if it's a fit: https://github.com/anthropics/skills/pull/1256
