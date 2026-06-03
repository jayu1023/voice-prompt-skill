---
name: voice-prompt
description: Voice dictation for Claude Code. Speak your prompt into the mic, words get auto-typed into the active Claude Code window, and a trigger phrase ("go", "send it", "hit enter", "submit") auto-presses Enter to send. Use when the user wants to talk to Claude Code instead of typing, asks for voice input, speech-to-text, dictation, mic input, hands-free coding, or says things like "I want to speak my prompts" / "type as I talk".
---

# voice-prompt — Speak to Claude Code

Turns your microphone into a hands-free input for Claude Code on macOS.

- **Records** continuously from the default mic
- **Transcribes** each chunk locally with faster-whisper (no API calls, no torch)
- **Types** the words into whichever window is focused (your Claude Code terminal)
- **Submits** the prompt when you say a trigger phrase: `go`, `send it`, `hit enter`, `submit`, `enter`
- **Stops** when you say: `stop listening`, `quit`, or `exit`

## When this skill is invoked

If the user is asking to **set up / install** voice input, run the setup flow:

1. Check whether deps are installed:
   ```bash
   python3 -c "import sounddevice, faster_whisper, numpy" 2>/dev/null && echo OK || echo MISSING
   ```
2. If `MISSING`, run the setup script and stream output back to the user:
   ```bash
   bash ~/.claude/skills/voice-prompt/setup.sh
   ```
3. Remind the user to grant **Microphone** and **Accessibility** permissions to their terminal app (Terminal.app, iTerm2, etc.) in **System Settings → Privacy & Security**. Without Accessibility, the typing-via-keystroke step will silently no-op.

If the user is asking to **start listening / dictate now**, launch the listener in a new Terminal window so it can speak into the *current* Claude Code session:

```bash
bash ~/.claude/skills/voice-prompt/launch.sh
```

This opens a separate Terminal window running the listener. The user clicks back into the Claude Code window, speaks, and watches their words appear.

If the user wants to **stop**: either say one of the stop words, or close the listener Terminal window, or Ctrl+C in it.

## Customizing trigger words

Edit `~/.claude/skills/voice-prompt/voice_prompt.py` — the `TRIGGER_WORDS` and `STOP_WORDS` sets near the top.

## Files in this skill

- `SKILL.md` — this file
- `voice_prompt.py` — the listener (Whisper + sounddevice + AppleScript)
- `setup.sh` — installs Python dependencies
- `launch.sh` — opens a new Terminal window running the listener

## Troubleshooting

- **Nothing types**: terminal app lacks Accessibility permission. System Settings → Privacy & Security → Accessibility → enable your terminal.
- **No audio captured**: terminal app lacks Microphone permission. Same path → Microphone.
- **Slow / wrong transcription**: edit `MODEL_SIZE` in `voice_prompt.py`. Default is `base.en`. Options: `tiny.en` (fastest), `small.en`, `medium.en` (most accurate, slow on CPU).
- **Trigger word fires mid-sentence**: the matcher only fires when the trigger word is the *last* word of a chunk, so brief pauses help. If it still misfires, change the trigger to something rarer like `"computer go"`.
