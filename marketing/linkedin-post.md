# LinkedIn — main feed post

Two variants. Longer than Twitter, story-driven. Attach the banner SVG (or a screenshot of it — LinkedIn doesn't render SVG inline) plus the demo SVG.

---

## Option A — story-led (ghostmode, professional)

> A weekend project I'm happy with: I built a voice dictation skill for Claude Code.
>
> The problem was simple. I write a lot of prompts. Long ones. With library names, function calls, and project-specific jargon. My hands are slower than my thinking.
>
> So I built a skill that listens. You speak; the words get typed into the chat. You say "go"; it presses Enter. Underneath it's faster-whisper running locally — no API calls, no cloud, your speech never leaves your machine.
>
> The part I'm most proud of is the learner. Every prompt you submit gets fed back to Whisper as priming context for the next round. After a week, it knows your codebase's vocabulary. It also has voice-controlled pause/resume, learner on/off toggle, and a user-editable vocab file for when you want explicit control.
>
> Cross-platform (macOS / Linux / Windows), MIT-licensed, ~330 lines of Python.
>
> Repo + animated demo: https://github.com/jayu1023/voice-prompt-skill
> PR to the official Anthropic Skills registry: https://github.com/anthropics/skills/pull/1256
>
> Feedback welcome — especially from anyone who's built accessibility tooling or worked with Whisper at scale.
>
> #ClaudeCode #AIEngineering #OpenSource #Accessibility

---

## Option B — outcome-led (lead with the win)

> Talked to my AI for 4 hours yesterday instead of typing. Wrote three features.
>
> I built a voice input skill for Claude Code that does what voice should always have done: listen continuously, type as you speak, submit when you say a trigger word. Locally. No cloud STT.
>
> Stack:
> ↳ faster-whisper for transcription (CTranslate2, no PyTorch dependency)
> ↳ AppleScript / xdotool / pyautogui for keystroke injection
> ↳ A small learning loop that biases Whisper with your previously-accepted prompts so it adapts to your vocabulary
>
> What it changed for me:
> 1. Long prompts stopped being a friction point
> 2. I started talking through problems before writing them (turns out that's a debugging technique)
> 3. My wrists stopped hurting at 6pm
>
> Open-sourced under MIT. PR to anthropics/skills is in review.
>
> Repo: https://github.com/jayu1023/voice-prompt-skill
>
> #AI #OpenSource #DeveloperTools #ClaudeCode

---

## Posting tips

- **Best time**: Tue/Wed 8-10am IST (1-3am UTC) or 5-7pm IST for your local audience
- **First comment**: drop the PR link in a comment, not the main post — LinkedIn de-ranks posts with multiple external links in the body
- **Engagement hook**: end with a question. Try replacing the last line with: *"Would you use voice input for AI tools? What's the friction that's stopped you?"*
- **Tag carefully**: tag @Anthropic only in a follow-up comment if it gets traction, not in the original post (avoids spam filter)
- **Hashtags**: keep to 3-5 max. Mix one broad (#OpenSource), one role-relevant (#AIEngineering), one product (#ClaudeCode)

## Reusable snippets

**Reply when someone asks "how accurate is it?"**:
> Out of the box on a Mac M2: ~95% on conversational prompts, drops to ~80% on dense code/jargon. After a week with the learner on, the jargon accuracy jumps significantly because Whisper biases toward terms you've already submitted. The base.en model is the sweet spot — small.en is better but visibly slower on CPU.

**Reply when someone asks "why not Dragon / native macOS dictation?"**:
> Both work but neither integrates with the "say go to submit" workflow, and macOS dictation needs the system-wide Fn+Fn shortcut. This is built specifically for the cadence of prompting an AI: continuous listening, trigger-based submission, vocabulary adaptation to your codebase.
