# Output template

Keep the `##` headings exactly as written so tools can find them. Write the content in the user's language: the Summary, every note under a table, the tally notes and the Limits. Lyrics quoted in the report stay in the song's language. No preamble and no closing summary: the first line of your reply is the `#` heading.

```markdown
# Originality check: <title, or "Untitled">

## Summary
<two or three sentences: the most serious overlap, how big its risk is and why, and what you recommend. Recommend, never order: the user decides. Do not restate counts or line numbers; the tally line under the report has the counts>

## Originality report
| # | Unit | Text | Verdict | Query | Evidence (song · artist · URL) | Why it matters |
| --- | --- | --- | --- | --- | --- | --- |
Clear: n · Caution: n · Match: n · Unverified: n

## Limits
This checks lyrics and titles against what web search can find. It does not check melody, audio or arrangement. To check the audio, upload the finished track to YouTube as private first and read the copyright result in the upload's Checks step. Verdicts are made by an AI from search results and can be wrong both ways, so open the evidence links before relying on them. Not finding a match is not proof of originality, and a clear report is not a guarantee against copyright claims. Lyrics written by an AI without your own creative changes may not be protected by copyright in some countries, including the US; rewrite them in your own words if you need that protection. This is not legal advice and not a substitute for consulting a qualified attorney. You decide whether to release a song and remain responsible for it, including the terms of the music generator you use (for example, whether your plan allows commercial use) and any rules on labelling AI-generated music. For a commercial release, consider professional rights clearance.
```

## Rules for the template

- One row for the title and one row for every distinct sung line. Never group lines into one row, even when they are all Clear.
- Line-break phrases may share one row per section when every phrase in it is Clear. Give any phrase that is not Clear its own row.
- Every Match and Caution row, and every Clear row that is a stock phrase or a shared title, has a label from `references/originality-check.md` 'Why it matters' in the last column. Leave it empty for other Clear rows.
- Every Match and Caution row has the URL of the lyrics page you opened, in that row. Repeat the URL when several rows hit the same song. Never write "same as row N" instead of a link: readers copy single rows.
- Every unit you could not search appears as Unverified, with the reason.
- Count the table rows after you finish it. The numbers in the Summary and in the tally line must match the table exactly. The Summary uses the same verdict as the row: never call an overlap confirmed when its row says Unconfirmed, and never call a Match only a risk.
- A title shared only with little-known songs whose lyrics are different is a Clear row labelled Shared title, with one of those songs linked. Do not recommend a new title for it.
- Do not write replacement lines or a replacement title. This edition only checks; the Summary says which lines to change, not what to change them to.
- Do not write syllable counts, word counts or claims about tense anywhere in the output. To show an overlap, quote the matching words instead of counting them. Do not put counts in row labels.
- The Query cell shows the search you ran for that unit.
- Unit names (Title, Line, Line break), verdicts (Match, Caution, Clear, Unverified) and the 'Why it matters' labels stay in English in every language. Everything around them follows the user's language.
- Quote at most the single matching line of an existing song.
