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

## How they were tested

Each skill is run on test cases with known problems planted in them, and every output is checked automatically against what was planted.

- lyrics-originality-check: Tested on 6 planted cases: Claude Sonnet 6/6, Claude Haiku 4/6. A separate reviewer (Claude Opus) re-ran the searches on the Claude Sonnet reports and found 0 critical, 3 major and 11 minor issues.

## License

MIT. See `LICENSE`.

Made by umsungjun · https://umsungjun.com
