# Agent Skills by umsungjun

Free Agent Skills for Claude Code and other assistants that read `SKILL.md` folders. Each one is tested on planted cases before release, and the README of each skill says what it does not do.

## Install (Claude Code)

```shell
claude plugin marketplace add umsungjun/skills
claude plugin install lyrics-originality@umsungjun-skills
```

Or copy a skill folder from `plugins/<plugin>/skills/` into `~/.claude/skills/`.

## Skills

| Skill | Plugin | What it does |
| --- | --- | --- |
| [lyrics-originality-check](plugins/lyrics-originality/skills/lyrics-originality-check/README.md) | lyrics-originality | Check song lyrics and a title against existing songs before you release them. |

## Paid skills

Longer workflows, sold on Capafy as one-time downloads. Each listing shows its test results and limits.

| Skill | Price | What it does |
| --- | --- | --- |
| [biography-studio](https://capafy.ai/agent/biography-studio-fact-checked-video-script-kit/4311341585) | $9 | Turn a real person's life into a fact-checked video script, period character sheets and scene image prompts for faceless biography, history and documentary channels. |
| [crayon-ready](https://capafy.ai/agent/crayon-ready-kids-story-coloring-book-maker/6761895772) | $7 | Make a printable story coloring book as a finished PDF from an idea or from a story the user wrote. |
| [handed-down](https://capafy.ai/agent/handed-down-recipe-cards-to-family-cookbook/6585384738) | $9 | Turn photos of handwritten family recipe cards into a printed family cookbook. |
| [originality-songwriter](https://capafy.ai/agent/originality-songwriter-lyrics-plagiarism-check/6402665676) | $5 | Write original song lyrics and a Suno style prompt with plagiarism checks built in, or check lyrics you already have. |
| [read-aloud-ready](https://capafy.ai/agent/read-aloud-ready-kids-story-picture-book-kit/3387001360) | $5 | Turn a children's story the user wrote (or a short premise) into a picture book or story-video plan, and check it before it reaches a child. |
| [verified-shorts](https://capafy.ai/agent/verified-shorts-fact-checked-short-video-scripts/2162258926) | $5 | Write a ready-to-record faceless short video script (YouTube Shorts, Reels, TikTok; 30 to 60 s) in which every narrated fact and every on-screen word is backed by a sentence quoted from a source page that was opened, then re-checked by a separate checker who recomputes the numbers. |

## How they were tested

Each skill is run on test cases with known problems planted in them, and every output is checked automatically against what was planted.

- lyrics-originality-check: Tested on 6 planted cases: Claude Sonnet 6/6, Claude Haiku 4/6. A separate reviewer (Claude Opus) re-ran the searches on the Claude Sonnet reports and found 0 critical, 3 major and 11 minor issues.

## License

MIT. See `LICENSE`.

Made by umsungjun · https://umsungjun.com
