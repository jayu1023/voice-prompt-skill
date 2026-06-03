# How to publish this skill

Two distribution paths — do **#1 first** (own repo), then **#2** (official registry) for max reach.

---

## 1. Push to your own GitHub (5 minutes)

```bash
cd ~/Downloads/voice-prompt-skill

git init -b main
git add .
git commit -m "Initial release: voice-prompt skill for Claude Code"

# Create the repo on GitHub (CLI):
gh repo create jayu1023/voice-prompt-skill \
  --public \
  --description "🎙 Voice dictation for Claude Code — speak your prompts, say 'go' to submit. 100% local via faster-whisper." \
  --source=. \
  --remote=origin \
  --push

# Or manually:
# 1. Go to https://github.com/new
# 2. Repo name: voice-prompt-skill
# 3. Public, no README/license/.gitignore (we already have them)
# 4. Then:
#    git remote add origin git@github.com:jayu1023/voice-prompt-skill.git
#    git push -u origin main
```

### Suggested GitHub repo settings

- **Description**: `🎙 Voice dictation for Claude Code — speak your prompts, say "go" to submit. 100% local via faster-whisper.`
- **Website**: leave blank or link to a demo video
- **Topics** (paste these into the "topics" field on the repo page):
  ```
  claude-code claude voice-input speech-to-text whisper faster-whisper
  dictation accessibility hands-free productivity macos linux windows
  python ai-coding-tools anthropic skill
  ```
- Enable **Discussions** so users can ask questions
- Enable **Issues**

### Promote it

- Tweet/post with the install one-liner
- Post in [r/ClaudeAI](https://reddit.com/r/ClaudeAI) and [r/Anthropic](https://reddit.com/r/Anthropic)
- Add to Hacker News (Show HN: voice dictation for Claude Code)
- Drop in the Anthropic Discord `#community-projects` channel
- Record a 30-second screen recording, drop it in `docs/demo.gif`, and re-push

---

## 2. Submit to the official `anthropics/skills` registry

This is what powers `npx skills add <name>` and `npx skills list`.

```bash
# Fork and clone the official registry
gh repo fork anthropics/skills --clone --remote
cd skills

# Create a feature branch
git checkout -b add-voice-prompt-skill

# Add your skill — exact path layout the registry uses:
mkdir -p skills/productivity/voice-prompt
cp ~/.claude/skills/voice-prompt/SKILL.md       skills/productivity/voice-prompt/
cp ~/.claude/skills/voice-prompt/voice_prompt.py skills/productivity/voice-prompt/
cp ~/.claude/skills/voice-prompt/setup.sh       skills/productivity/voice-prompt/
cp ~/.claude/skills/voice-prompt/launch.sh      skills/productivity/voice-prompt/
cp ~/Downloads/voice-prompt-skill/README.md     skills/productivity/voice-prompt/
cp ~/Downloads/voice-prompt-skill/LICENSE       skills/productivity/voice-prompt/

git add skills/productivity/voice-prompt
git commit -m "Add voice-prompt: hands-free voice dictation skill"
git push -u origin add-voice-prompt-skill

# Open the PR
gh pr create --base main \
  --title "Add voice-prompt skill" \
  --body "Adds a local-first voice dictation skill that types into the active Claude Code window and submits on a trigger word. Uses faster-whisper, no API calls. Cross-platform (macOS/Linux/Windows)."
```

> ⚠️ Check the repo's CONTRIBUTING.md before submitting — directory layout and required metadata may have changed. Match the conventions of an existing skill in the same category.

---

## 3. Optional: add it to your own plugin marketplace

If you want a **single repo that hosts many of your skills** (so users can `/plugin marketplace add jayu1023/claude-skills` and get everything you publish in one go):

```bash
gh repo create jayu1023/claude-skills --public \
  --description "Limbani Jay's collection of Claude Code skills"
cd claude-skills
git init -b main

mkdir -p skills/voice-prompt
cp -r ~/.claude/skills/voice-prompt/* skills/voice-prompt/

# Add a marketplace manifest:
cat > marketplace.json <<EOF
{
  "name": "limbani-skills",
  "owner": "jayu1023",
  "skills": [
    {
      "name": "voice-prompt",
      "path": "skills/voice-prompt",
      "description": "Voice dictation for Claude Code"
    }
  ]
}
EOF

git add . && git commit -m "Init marketplace with voice-prompt"
git push -u origin main
```

Users register with:
```bash
# In Claude Code:
/plugin marketplace add jayu1023/claude-skills
```
