# Lyrics Originality Check

A free Agent Skill that checks song lyrics and a title against existing songs before you release them. It searches the title, every sung line of four or more words and every phrase that runs across a line break as an exact phrase, opens the lyrics pages to confirm each hit, and gives you a report with a verdict, the search it ran and an evidence link for every line.

Made for lyrics written with AI music generators such as Suno or Udio. Not affiliated with Suno, Inc. or Udio. Needs an AI assistant with web search. Checks lyrics and titles only, not melody or audio, and it is not legal advice.

## Install

Claude Code, as a plugin:

```shell
claude plugin marketplace add umsungjun/skills
claude plugin install lyrics-originality@umsungjun-skills
```

Or copy the `lyrics-originality-check` folder into `~/.claude/skills/`. Other assistants that read `SKILL.md` folders can use the same folder in their own skills directory.

## Use

> Check these lyrics for overlap with existing songs. Title: <your title>
>
> <your lyrics>

A full song takes a few minutes and dozens of web searches, because every line and line break is searched. On a Claude subscription this counts toward your usage.

## What you get

- A verdict for the title and every sung line: Match, Caution, Clear or Unverified
- The exact search behind each verdict, and for every Match or Caution the song, the artist and the lyrics page that showed the words
- A label saying why each overlap matters (copied lyric, hook copy, title, stock phrase and so on) and a short summary of the biggest risk
- Lines that could not be searched are listed as Unverified, never counted as clear

## Free and full editions

| | This skill (free) | Originality Songwriter (paid) |
| --- | --- | --- |
| Checks title, lines and line breaks with evidence links | Yes | Yes |
| Suggests a replacement for each flagged line and searches it | No | Yes |
| Writes a new song around your own lines, checking while it writes | No | Yes |
| Suno style prompt, exclude list and length estimate | No | Yes |

The paid edition is on Capafy: https://capafy.ai/agent/originality-songwriter/6402665676

## Limits

- English lyrics. Search engines index lyrics in other languages much less well; for other languages the report says the check is weaker.
- Verdicts are made by an AI from search results and can be wrong both ways. Open the evidence links before relying on them.
- Not finding a match is not proof of originality, and a clear report is not a guarantee against copyright claims.
- You decide whether to release a song and remain responsible for it, including the terms of the music generator you use.

## License

MIT. See `LICENSE.md`.

Made by umsungjun · https://umsungjun.com
