# LinkedIn Profile → Featured / Projects entry

Structured metadata for adding voice-prompt to your LinkedIn profile under **"Projects"** (or "Featured" if you want it more visible).

## How to add it on LinkedIn

1. Go to your profile → **Add profile section** → **Additional** → **Add projects**
2. Fill the form with the fields below

---

## Field-by-field

### Project name
```
voice-prompt — voice dictation for Claude Code
```

### Start date
```
2026-06-01
```

### End date (or "currently working on")
Check **"I am currently working on this project"** (signals active maintenance to recruiters).

### Project URL
```
https://github.com/jayu1023/voice-prompt-skill
```

### Associated with
Pick your current company OR leave blank if it's a side project. Side-project framing reads as initiative.

### Description (LinkedIn caps at 1,000 chars — this is 740)
```
Open-source skill for Claude Code that lets developers dictate prompts instead of typing. Built because long prompts and dense codebase vocabulary made typing a bottleneck during AI-assisted development.

How it works: a Python listener captures mic audio, transcribes locally with faster-whisper (CTranslate2 backend, no PyTorch), types the words into the focused window via platform-native input APIs, and submits on a configurable trigger phrase ("go", "send it"). A built-in learning loop biases the model with the user's accepted prompts so accuracy improves over time without manual tuning.

Cross-platform (macOS/Linux/Windows), 100% local transcription, MIT-licensed, ~330 LoC of Python. PR submitted to the official anthropics/skills registry.

Stack: faster-whisper, sounddevice, AppleScript / xdotool / pyautogui.
```

### Contributors
Add **"Solo project"** or list collaborators if any.

### Skills used (LinkedIn skill tags — type each one and pick from the dropdown)
- **Python**
- **Open Source**
- **AI / Machine Learning**
- **Speech Recognition**
- **Cross-Platform Development**
- **macOS Development**
- **Developer Tools**
- **Accessibility**
- **API Integration** *(only if you frame faster-whisper as API)*

> Pick 4-6. More than 6 dilutes the signal.

---

## Optional: Pin to "Featured" section

LinkedIn's **"Featured"** section sits above experience and is more visible than Projects. Use the same fields but add a **cover image**.

### Recommended cover image
- Use `docs/banner.svg` exported to PNG at 1200×627 (LinkedIn's link card spec)
- Tool: `rsvg-convert docs/banner.svg -w 1200 -h 627 -o cover.png` (install via `brew install librsvg`)
- Or open the SVG in a browser at 100% zoom and screenshot

### Featured-entry copy (shorter, ~280 chars — LinkedIn truncates)
```
🎙 voice-prompt — a local-first voice dictation skill for Claude Code. Speak, watch words appear, say "go" to submit. Learns your codebase's vocabulary over time. 100% local via faster-whisper. MIT. ⭐ Star it if you'd use this.
```

---

## What to put in your headline (optional)

If you're rebranding around this work, consider rotating your LinkedIn headline to lead with it for a week:

**Before**: `Software Engineer at <company>`
**After**:  `Building voice & AI tooling for developers · voice-prompt for Claude Code (OSS) · <company>`

Switch back after the launch wave.

---

## Cross-post strategy

1. **Day 0 (publish day)**: LinkedIn main feed post (use `linkedin-post.md` Option A)
2. **Day 1**: Add Featured/Project entry — different surface, doesn't compete with the feed post
3. **Day 3**: Comment on the original post with the PR-merged update or a usage stat ("X stars in 48 hours")
4. **Day 7**: Write a longer-form LinkedIn article (~800 words) about the build process, technical decisions, and what you learned. This drives 2-3× the impressions of a regular post when written well.
