# Marketing kit — voice-prompt launch

Ready-to-paste copy for the launch.

| File | Purpose |
|---|---|
| [`twitter.md`](twitter.md) | 3 tweet variants (short / punchy / 5-tweet thread) + hashtags + reply hooks |
| [`linkedin-post.md`](linkedin-post.md) | 2 LinkedIn feed-post variants (story-led / outcome-led) + posting tips |
| [`linkedin-project.md`](linkedin-project.md) | Structured fields for adding voice-prompt to your LinkedIn Projects / Featured section |

## Suggested 7-day launch sequence

| Day | Action | File |
|---|---|---|
| 0 (Tue/Wed AM) | Tweet — Option A or B | `twitter.md` |
| 0 (Tue/Wed PM) | LinkedIn feed post — Option A | `linkedin-post.md` |
| +1 | Add to LinkedIn Projects | `linkedin-project.md` |
| +1 | Post to r/ClaudeAI + Anthropic Discord #community-projects | n/a |
| +2 | Show HN: "voice dictation for Claude Code — local-first" | n/a |
| +3 | If traction: quote-tweet thread with a usage story | `twitter.md` Option C |
| +7 | LinkedIn long-form article (800 words on the build) | (write fresh) |

## Assets

- **Animated SVG banner**: `../docs/banner.svg` — use as repo header
- **Animated SVG demo**: `../docs/demo.svg` — use in posts, embeds, READMEs
- **PNG export for LinkedIn link cards**: `rsvg-convert ../docs/banner.svg -w 1200 -h 627 -o cover.png` (after `brew install librsvg`)

## Key links to reuse everywhere

- Repo: https://github.com/jayu1023/voice-prompt-skill
- Install one-liner: `git clone https://github.com/jayu1023/voice-prompt-skill.git && cp -r voice-prompt-skill/skill ~/.claude/skills/voice-prompt && bash ~/.claude/skills/voice-prompt/setup.sh`
- PR to anthropics/skills: https://github.com/anthropics/skills/pull/1256

## Tone guidelines (ghostmode)

- Builder-to-builder, not marketer-to-audience
- Lead with the problem you faced, not the solution's features
- Show your work — name the libraries, the line count, the trade-offs
- Avoid: "revolutionize", "game-changer", more than one exclamation point
- Use: specific numbers (~330 LoC, 5× faster, ~150MB model, ~95% accuracy)
- End posts with a question or an invitation, not a CTA
