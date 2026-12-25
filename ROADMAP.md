# Roadmap

This file lists what furbish does, what it gets wrong or doesn't do yet, and what is not coming. What changed, and when, is in [CHANGELOG.md](CHANGELOG.md). Dates are not promised. This is a personal tool.

## Aims

furbish tidies GitHub pull request and issue text before it is posted. It is built to:

- use the Python standard library only
- do the job with scripts first; a model is optional and small
- never touch the network
- stay quiet: nothing printed on a pass

## Rules for anything new

- a test on a made-up draft, never a real post
- a 262 KB draft, GitHub's comment ceiling, still checks in under 1 second. That is 65,536 characters of 4 bytes each; `check` itself flags a draft over 65,536 bytes, to be safe
- anything furbish prints makes sense to someone who has never seen it
- a word list comes with its licence, read before anything is copied

## Done

What each part does is described in [CHANGELOG.md](CHANGELOG.md).

- [x] The reader: finds the sentences in a draft the way GitHub reads it, skipping code, comments, tables, fold titles and the footer, and numbers them S1, S2 and so on. It knows GitHub's HTML blocks, and finds `<pre>`, `<script>`, `<style>` and `<textarea>` inside lists and quotes too. Every command reads a draft the same way.
- [x] Config: rules per repo, and per kind of post inside a repo, in one file ([CONFIG.md](CONFIG.md)). A mistake names the file and the setting.
- [x] `check`: prints only the problems. It covers length, reading grade, shas and links in backticks, blank lines in and after folds, text beside a fold's tags, comments and fold titles that never close, loose licence names (but not in a web address, a file name or a server version such as `Apache 2.4`), @ mentions, the TL;DR, the footer, and banned or private words.
- [x] Outside checkers: Vale, Harper, or any tool that prints one problem per line. Each is stopped after 60 seconds, or after 64 MB of normal output or of error output.
- [x] `set`: swaps one sentence by its id, and refuses a rewrite that drops a number, sha, code or a "not" that has to stay.
- [x] `fix`: only safe, mechanical edits, shown first and written only with `--write`. A second run changes nothing, bar the case under Known gaps.
- [x] `split`: suggests where a hard sentence could be cut in two.
- [x] Word lists from proselint, write-good, GNU diction and vale-ai-tells, off unless a profile turns them on.
- [x] Harper's grammar checks, with only the fixes a profile allows.
- [x] Tests on made-up drafts, with a timing test for each command. Every command was read blind by another model, and the whole project by a stronger one, most recently Fable 5.2 on 25 December 2026.

## Next

- [x] A fresh blind review on Fable 5.2 before the first release. It ran on 25 December 2026. Its findings were fixed or are under Known gaps.
- [x] The first release, v0.1.0, on 25 December 2026: the version and its test, a dated CHANGELOG section and release notes, then the tag and a GitHub release.

## Known gaps

Things furbish gets wrong or doesn't check yet. The likeliest ones to meet come first. None of them makes furbish crash. A few can change what a post says or shows: `fix` can add blank lines inside a code example, take backticks off text that should keep them or, with word swaps on, drop a word you needed, and `set` can drop a link. Run those two without `--write` first, and read the change.

- [ ] `check --post` calls some short plain sentences too hard: "Updated the documentation." reads as grade 16.
- [ ] A command in backticks that holds a URL is flagged and nothing clears it: ``Run `git clone https://example.com/widget.git` first.``
- [ ] Code in a quote, or fenced four spaces deep under a numbered step, is read as prose: an `@decorator` line there is flagged as a mention.
- [ ] Any hex with a digit and a letter is called a commit sha: a container id such as `3f4e5a6b7c8d` is flagged, and `fix` takes its backticks off.
- [ ] A config with repo profiles and no `default_repo` checks none of their rules without `--repo`, and says nothing: a `private` path passes.
- [ ] `set` can drop a link: "See [the guide](https://example.com/guide) for the 3 steps." can become "See the 3 steps."
- [ ] `check --post` grades the log inside a `<pre>`: a short Python traceback can read as grade 26.
- [ ] The licence rule flags some text that is fine: a badge's picture text, as in `[![License: GPL v3](badge.svg)](LICENSE)`, and the web server in "We run this behind Apache 2 on the staging box." It also misses a name beside one it does not know: `Fancy/GPLv2` reads as a folder.
- [ ] A code fence that starts on a list item's own line, as in ``1. ```sh``, is not read as one. After the command and the closing fence, a later `@someone` is not flagged. A fold shown as an example in such a fence is checked as a real one, and `fix` adds blank lines to the code.
- [ ] Plain HTML right under `</details>`, such as `<sub>Tested on two PCs.</sub>`, is flagged although it holds no Markdown.
- [ ] `split` can offer a cut that makes no sense: "pages 3 - 5 of the report" is cut into "pages 3." and "5 of the report".
- [ ] A `<div>` that opens on a list item's own line is not seen as an HTML block: `fix` takes the backticks off a commit sha inside it, although that text shows as it is written.
- [ ] With the `proselint` list, `check` says to write "clock" for "time clock" in "The compile time clock is wrong.", and with `word_swaps` on `fix` makes that change.
- [ ] `fix` does not always say what it left undone. It says nothing about a gap it leaves alone, such as under the summary of a fold indented four spaces in a nested list. When it refuses because a change would alter how the draft is built, it names no line, as with an indented stack trace right under `</summary>`.
- [ ] Some text that shows raw is missed: `</details>`, `<br>`, then `**Next** part`, or a `<pre>` right under `<details>` with a blank line in its log.
- [ ] `fix` can need two runs when a list item with its own fold sits right under a `</details>` or `</summary>` line: it is not a list until the first blank line goes in.
- [ ] A `<!--` in the middle of a line that never closes hides a later `@someone` from the mention rule, though GitHub shows it.
- [ ] Two kinds of open comment are missed: a `<!--` in the middle of a line inside an HTML block, and one that Markdown cuts short, such as a comment with a blank line in it right under `</details>`, with another blank line after it. Both can hide the rest of the post.
- [ ] "Fig. 3" ends a sentence, so "See Fig. 3 for more." is read as two.
- [ ] Speed: on the worst made-up 262 KB drafts found, `fix` takes about 1.3 s of CPU time, `check --post` 1 s, `split` 0.9 s and `set` 0.8 s, with every word list and most other rules on. An ordinary draft of that size takes a quarter of a second or less (Python 3.14 on a fast desktop, 25 December 2026).

## Ideas, not decided

- A small local model to reword hard sentences. CoEdIT-small and CoEdIT-base were measured on 14 Nov 2026 on 50 made-up hard sentences. They dropped the backticks from every bit of code, lowered the reading grade by only 0.5 to 1.2, and got at most 1 sentence under grade 10 with everything kept. Not good enough to use; `split`, `set` and a person stay the way to fix a hard sentence.

## Not coming

- Discord, chat or email. furbish is for GitHub posts only.
- Posting anything for you.
- Anything that needs the network.
