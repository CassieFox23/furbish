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

The detail of each piece is in [CHANGELOG.md](CHANGELOG.md).

- [x] The reader: finds the sentences in a draft the way GitHub reads it, skipping code, comments, tables, fold titles and the footer, and numbers them S1, S2 and so on. Every command reads a draft the same way.
- [x] Config: rules per repo, and per kind of post inside a repo, in one file ([CONFIG.md](CONFIG.md)). A mistake names the file and the setting.
- [x] `check`: prints only the problems. It covers length, reading grade, shas and links in backticks, blank lines in folds, loose licence names, @ mentions, the TL;DR, the footer, and banned or private words.
- [x] Outside checkers: Vale, Harper, or any tool that prints one problem per line. Each is stopped after 60 seconds, or after 64 MB of normal output or of error output.
- [x] `set`: swaps one sentence by its id, and refuses a rewrite that drops a number, sha, code or a "not" that has to stay.
- [x] `fix`: only safe, mechanical edits, shown first and written only with `--write`. A second run changes nothing.
- [x] `split`: suggests where a hard sentence could be cut in two.
- [x] Word lists from proselint, write-good, GNU diction and vale-ai-tells, off unless a profile turns them on.
- [x] Harper's grammar checks, with only the fixes a profile allows.
- [x] Tests on made-up drafts, with a timing test for each command. Every command was read blind by another model, and the whole project once by a stronger one.

## Next

- [ ] A fresh blind review on Fable 5.2 before the first release (the 10 Nov 2026 review ran on Fable 5.1). Its findings get fixed, or land under Known gaps.
- [ ] The first release, v0.1.0: the version and its test, a dated CHANGELOG section and release notes, then the tag and a GitHub release.

## Known gaps

Things furbish gets wrong or doesn't check yet. None of them crashes or loses text.

- [x] Text straight after `</details>` with no blank line shows as raw Markdown on GitHub, and nothing checks for it.
- [x] A fold with no `<summary>` shows its body as raw Markdown on GitHub, and nothing checks for it.
- [x] An empty fold (a summary and nothing else) is asked for a blank line it doesn't need.
- [x] A fold inside a quote is flagged even when its `>` line is blank, and `fix` can't clear it.
- [x] A `<pre>`, `<script>`, `<style>` or `<textarea>` block is only seen when it starts at the left margin. In a list item or a quote, the fold rule still asks for a blank line inside it, where GitHub would show it as an empty line.
- [x] A fold, then a `<script>` holding `<!--`, then a second fold: `fix` needs two runs to finish.
- [x] The licence rule reads names inside links and file names (`COPYING.GPLv3`), and takes "Apache 2.4", the web server, for the Apache 2.0 licence.
- [ ] Speed: on the worst made-up drafts found, `set` takes about 0.75 s and `split` about 0.6 s on a fast desktop, against 0.17 s for a normal 262 KB draft (hyperfine, 14 Nov 2026). GitHub's CI runners are about twice as slow. No single slow spot was found.
- [ ] A list item that starts with a code fence hides the rest of the draft: after ``1. ```sh``, the command and the closing fence, a later `@someone` is not flagged.
- [ ] A fold shown as an example in a code fence inside a list is checked as a real one: with ``- ```html`` on the item line, `fix` adds blank lines to the code.
- [ ] Plain HTML right under `</details>`, such as `<sub>Tested on two PCs.</sub>`, is flagged although it holds no Markdown.
- [ ] Some text that shows raw is missed: `</details>`, `<br>`, then `**Next** part`, or a `<pre>` right under `<details>` with a blank line in its log.
- [ ] A licence badge is flagged for its picture text, as in `[![License: GPL v3](badge.svg)](LICENSE)`.
- [ ] `check --post` grades the log inside a `<pre>`: a short Python traceback can read as grade 26.
- [ ] `fix` says nothing about a gap it leaves alone, such as under the summary of a fold indented four spaces in a nested list.
- [ ] When `fix` refuses because a change would alter how the draft is built, it names no line, as with an indented stack trace right under `</summary>`.
- [ ] `fix` can need two runs when a list item with its own fold sits right under a `</details>` or `</summary>` line: it is not a list until the first blank line goes in.
- [ ] A licence name furbish does not know hides the other one in a slash pair: `Fancy/GPLv2` reads as a folder.
- [ ] `check --post` calls some short plain sentences too hard: "Updated the documentation." reads as grade 16.
- [ ] A command in backticks that holds a URL is flagged and nothing clears it: ``Run `git clone https://example.com/widget.git` first.``
- [ ] Code in a quote, or fenced four spaces deep under a numbered step, is read as prose: an `@decorator` line there is flagged as a mention.
- [ ] Any hex with a digit and a letter is called a commit sha: a container id such as `3f4e5a6b7c8d` is flagged, and `fix` takes its backticks off.
- [ ] The web server's name is flagged as a licence: "We run this behind Apache 2 on the staging box."
- [ ] A config with repo profiles and no `default_repo` checks none of their rules without `--repo`, and says nothing: a `private` path passes.
- [ ] `set` lets a link go: "See [the guide](https://example.com/guide) for the 3 steps." can become "See the 3 steps."
- [ ] `split` can offer a cut that makes no sense: "pages 3 - 5 of the report" is cut into "pages 3." and "5 of the report".
- [ ] A `<!--` in the middle of a line that never closes hides a later `@someone` from the mention rule, though GitHub likely shows it.
- [ ] "Fig. 3" ends a sentence, so "See Fig. 3 for more." is read as two.

## Ideas, not decided

- A small local model to reword hard sentences. CoEdIT-small and CoEdIT-base were measured on 14 Nov 2026 on 50 made-up hard sentences. They dropped the backticks from every bit of code, lowered the reading grade by only 0.5 to 1.2, and got at most 1 sentence under grade 10 with everything kept. Not good enough to use; `split`, `set` and a person stay the way to fix a hard sentence.

## Not coming

- Discord, chat or email. furbish is for GitHub posts only.
- Posting anything for you.
- Anything that needs the network.
