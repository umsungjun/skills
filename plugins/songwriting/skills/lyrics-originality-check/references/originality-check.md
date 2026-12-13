# Strict originality check

Search engines index lyrics pages by their words, so an exact-phrase search finds most copied lines. This check runs that search on every unit below, confirms each hit on the page itself, and never treats a search it could not run as a pass.

## What to check

| Unit | How |
| --- | --- |
| Title | Search `"<title>" song` and `"<title>" lyrics`. Also try the spaced and joined spellings ("Night Glass" and "Nightglass"). Note how well known each song with that title is: whether it charted, has its own encyclopedia page, or fills the results |
| Every sung line of 4 words or more | Search `"<line>" lyrics` as an exact phrase. Check every line, not only new ones |
| Overlaps across line breaks | For every line break, join the last 3 words of the line before it and the first 3 words of the line after it, and search exactly that 6-word phrase: `"<phrase>" lyrics`. Do not add a word to either side: a longer phrase hides songs that contain only the six. When a section repeats back to back (a chorus sung twice), the join from its last line into its first line is a line break too. This catches a copied line whose break was moved. Search each distinct break once; a repeated chorus counts once. A song usually needs 15 to 30 of these searches. Never skip them to save time |
| Chorus lines | Every chorus and hook line, short ones included, is searched like any other line. A chorus line that uses the key words of a well-known hook is Match labelled Hook copy. If its key phrase is a stock phrase found in many songs ("windows down", "take my hand"), the row is Caution labelled Stock phrase, because it sits in the hook |
| Short lines (3 words or fewer) outside the chorus | Not searched on their own; the line-break phrases cover them. They still get a row. A short line that is itself a well-known song's title or hook ("Let it be") is searched like a title |

Skip section tags in square brackets and performance notes in parentheses. They are not sung.

When many units need searching, search in parallel or batch them, but do not skip any. A partial check reported as complete is worse than no check.

If the search tool refuses a query or returns an error, try once more before giving up: move the phrase by one word (for a line break, take 2 words before it and 4 after), or drop the word `lyrics`. A retry that runs and finds nothing is Clear. Only when the retry also fails is the unit Unverified; say what was tried.

## Lyrics not in English

These searches were tested on English lyrics. Search engines index lyrics in other languages much less well: in a Korean test on 2026-11-13, well-known lines came back with no result. If most of the lyrics are not in English, still run every check, and open the Summary with one sentence saying so: the check is weaker for this language, lines marked Clear may still be in existing songs, and the user should also search the lines on a lyrics service in that language (for Korean, the lyrics search of Melon, Genie or Bugs). Never present such a report as complete.

## Confirm before you judge

Search results return page titles and short snippets, not full lyrics. If any result points to a released song whose lyrics may contain the words, open it before deciding. Never set a lead aside as weak without opening it. A line is Clear only when no result showed the words.

A line of four or five everyday words ("take my hand tonight") is likely to be in some released song. Read the results' snippets and open likely pages; if any song's lyrics contain the line, it is at least Caution.

Prefer evidence pages that show the same song in every country: Songfacts, Wikipedia, the artist's or label's site, a lyrics site. Shazam and Apple Music links can open a different song in some countries; use one only when nothing else showed the words, and keep the song and artist named next to it.

The page you cite must load and show the matching words. A page that returned an error, shows only "Loading lyrics" or shows no lyric text is not evidence; find another. The song and artist you name must be the ones on that page, and prefer the original recording's page to a cover's.

 Before you mark a match, open the lyrics page and confirm the same words appear in the song's lyrics, not in a comment, an ad or a different song on the same page. Lyrics sites often block automated visits. If the page you need will not open, search `<song> <artist> lyrics` and open at least three different results, for example Songfacts, AZLyrics, Lyrics.com, Musixmatch, the lyrics tab on Shazam and Genius. A guessed URL that returns 404 does not count as a try.

For a title, a page that names the song (an encyclopedia entry, a song-facts page, the artist's site) is enough for Match. The same holds for a sung line that is word for word a well-known song's title: it is Match labelled Title, or Hook copy when that title is also the song's chorus, and never Unconfirmed. For a lyric line, the page must show the words; an encyclopedia or song-facts page counts only if it quotes the line. If no page you opened shows the words, the verdict is Caution labelled Unconfirmed.

If the search points to a specific song but no page you opened shows the words, mark the unit Caution, never Unverified or Clear. Name the suspected song and artist, link the page you tried, and treat the unit like a match in the report.

## Verdicts

These follow how courts have treated lyrics and titles: titles and stock phrases are not protected by copyright on their own; distinctive lines, and several phrases from one song in the same order, can be; a recognisable copy counts even when the writer did not mean to copy. Themes, ideas and images are never protected, so a shared theme is Clear.

How well known a song is matters only for titles. Two songs with the same title and different lyrics are different songs, and many titles are shared by several little-known tracks. A copied line counts whether the song it came from is famous or not.

| Verdict | When |
| --- | --- |
| Match | A distinctive line of a released song appears word for word or with one word changed (4 or more consecutive identical words that are not a stock phrase). Several phrases of one song appear in the same order. The chorus uses the key words of a well-known hook. The title is the title of a well-known released song |
| Caution | A stock phrase that appears in many songs sits in the chorus or hook. The title differs from a well-known song's title by one word. The line is a well-known title turned around ("Years of holding back"). A search points to a known song with these words, but no page you opened showed them. If you notice that your chorus follows a famous hook's shape with different words, add a Caution row labelled Hook shape; you do not need to search for this |
| Clear | Searched, and no released song uses it. A stock phrase in a verse is Clear: mark it Stock phrase so the user knows. A title shared only with little-known songs whose lyrics are different is Clear: mark it Shared title and link one of those songs |
| Unverified | The search itself failed or no search tool exists. Never counted as clear. If a line search pointed to a song with these words, the verdict is Caution, not Unverified |

A stock phrase is one you can find in many unrelated songs ("take my hand tonight", "what doesn't kill me makes me stronger"). One song using it is not enough; if only one well-known song has it, it is that song's line.

### Why it matters

Every Match and Caution row, and every Clear row that is a stock phrase or a shared title, gets one of these in the report's last column. Use these words exactly.

| Label | Meaning | What the user should do |
| --- | --- | --- |
| Copied lyric | A distinctive line of a released song, word for word or one word changed. When the copied line is split across two lines, both rows get this label | The highest risk: copying a distinctive line has been found to infringe. Changing it is recommended. When the shared words are only four everyday words that go on differently in each song ("take me to the"), say the risk is lower and why |
| Same arrangement | Several phrases of one song in the same order | High risk. Changing it is recommended |
| Hook copy | The chorus uses the key words of a well-known hook | High risk: the hook is the part listeners recognise. Changing it is recommended |
| Title | Same title as a well-known song, or one word apart | Titles are not protected by copyright, but a famous title invites confusion and plagiarism accusations. A new title is recommended |
| Stock phrase | A common phrase found in many songs | Low legal risk. In a hook it sounds borrowed; consider fresher words |
| Shared title | Same title as little-known songs only, with different lyrics | A different song. Keeping the title is common; add a word if you want it to stand apart |
| Hook shape | Different words, but the shape and rhythm of a famous hook | May be a melody issue, which this check does not cover |
| Unconfirmed | Points to a song, but no page you opened showed the words | Open the link and check before release |

These describe the risk; they are not orders. Say how big the risk is and why, recommend, and leave the decision to the user.

Hooks that were actually caught while writing real songs, for calibration: "Light me up", "Cut me loose", "the night belongs to us", "Stand back". Each was a chorus line that a well-known song already owned.

## What the report records

Number lines by their position in the lyrics as given, counting every sung line from 1. Each row stands on its own: do not point to other rows by number.

For every unit: the text, the verdict, the query you ran, and for Match or Caution the song, the artist and the URL of the lyrics page you opened or tried. Count clear, caution, match and unverified units separately.
