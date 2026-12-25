# Changelog

Format after [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

## 0.1.1 - 2026-12-25

### Added

- `check` reports a comment that starts a line with `<!--` and never closes. GitHub hides everything after it.
- `check` reports a `<summary>` that never closes. The text after it becomes part of the title.
- `check` reports text on the same line as a `<details>` that has no summary there. It would not be formatted.
- A config with rules for repos, but no repo picked, now gets a one-line note on stderr. Before, those rules were skipped in silence. The exit code is the same.

### Changed

- `check --post` and `split` leave out sentences under eight words, up from three. One long word made a plain sentence such as "Updated the documentation." read as grade 16.
- A command in backticks may hold a web address, as in `git clone https://example.com/widget.git`. Only an address on its own is flagged.
- "Apache 2" is taken for the licence only when the line also names a licence, as in "Licensed under Apache 2". On its own it is usually the web server.
- A code such as `c0000005` in backticks now "looks like a commit id (sha)", because furbish can't tell the two apart. What gets flagged is the same.

### Fixed

- Code in a quote, and code in a list item or numbered step, is read as code: fenced or indented, at any depth, and with the fence on the item's own line. Before, an `@decorator` there was flagged as a mention, and `fix` could add blank lines to a fold shown as an example. Sentence numbers can shift in a draft that has such code.
- Text below a comment line right after `</details>` is now reported, and `fix` adds the blank line it needs.

## 0.1.0 - 2026-12-25

The first release. furbish checks and tidies GitHub pull request and issue drafts. It needs Python 3.11 or newer and only the standard library, and it never goes online itself.

### Added

#### `check`

- `furbish check DRAFT` prints one problem per line, as `path:line: message`, with the sentence number where there is one. It prints nothing when the draft passes.
- It looks for: a draft over 65,536 bytes; @ mentions; a commit sha or web address inside backticks; a missing blank line in a `<details>` fold (after `</summary>`, after `</details>`, or after `<details>` when there is no summary); text on the same line as `</details>`; and loose GPL, Apache or BSD licence names.
- A config adds rules for the first line, the TL;DR, the footer, banned phrases and private text.
- `--post` also flags each sentence at reading grade 10 or harder. The grade comes from word and sentence length. Headings, checkboxes, template lines and sentences under three words are left out.
- `--text` prints each flagged sentence under its problem.
- With no config, only the built-in rules run.
- Exit codes: 0 on a pass, 1 on problems, 2 when it cannot run.

#### `fix`

- `furbish fix DRAFT` shows its changes as a diff and saves them only with `--write`.
- It takes the backticks off a lone web address or lower-case commit sha, unless the address would show or link differently without them.
- It adds the blank lines `check` asks for in folds, but not inside a quote. Text sharing a line with `</details>` is yours to move.
- A config can add code formatting for quoted test names, CI check names and CI states, one-for-one word swaps, and chosen Harper fixes.
- It never edits code, comments, tables, block quotes, link text, headings, checkboxes, template lines or the footer. The one exception: a quoted test name such as `"test_open_file"` becomes code, if the config turns that on. The [roadmap](ROADMAP.md) lists the cases where it gets this wrong.
- It skips a paragraph it cannot read safely, and changes nothing if an edit would alter how the draft is built.
- Exit codes: 0 when done (with nothing printed if there was nothing to fix), 1 when it refuses a draft, 2 when it cannot run.

#### `set`

- `furbish set DRAFT ID TEXT` replaces the sentence with that number, such as `S12`. It shows a diff and saves only with `--write`.
- It refuses new wording that drops a number (minus signs count), a commit sha or inline code. Under a `keep_negation` heading, a sentence that says no must still say it, and the heading itself cannot be reworded so that it stops matching.
- It also refuses new wording that is empty, holds a line break, tab, comment or hidden character, or would change how the sentences around it read. A sentence that shares its lines with a comment may have to be changed by hand.
- Exit codes: 0 when done, 1 when refused, 2 when it cannot run.

#### `split`

- `furbish split DRAFT` shows where a hard sentence could be cut in two, when both halves read easier.
- It cuts only at a semicolon, a dash with spaces around it, or a comma before "and", "but", "so", "or" or "yet". It never cuts inside code, links or quotes, and skips a sentence over 2,000 characters.
- It never changes the draft. Take a suggestion with `set`. Exit codes: 0, or 2 when it cannot run.

#### Saving files

- `fix` and `set` keep line endings and the file mode. They refuse a draft that is not UTF-8, and will not save over one that is read-only or has a second name (a hard link).
- Neither keeps a backup, so commit or copy a draft before `--write`.

#### The config

- One optional TOML file, described in [CONFIG.md](CONFIG.md). furbish looks at `$FURBISH_CONFIG`, then `$XDG_CONFIG_HOME/furbish/config.toml`, then `~/.config/furbish/config.toml`.
- Rules it can set: a first-line prefix, a TL;DR, a footer, banned phrases, private text, templates to leave ungraded, lines or folds to leave ungraded, headings that must stay negative, names to put in code, word lists and outside checkers.
- A profile for each repo, picked with `--repo owner/name` or `default_repo`; a `[generic]` profile for all the others; and kinds inside a profile, picked with `--kind NAME`.
- A mistake in the file names the file and the key, and nothing runs until it is fixed.

#### Word lists

- Borrowed from proselint (BSD-3-Clause), write-good's too-wordy and weasel-words lists (MIT), GNU diction (GPL-3.0-or-later) and vale-ai-tells (MIT). All are off until a profile names them.
- `check` flags each phrase it finds in the prose, outside code and web addresses, and names the list.
- With `word_swaps`, `fix` makes the one-for-one swaps. It holds back where a swap could change the meaning, as in "connect up to three times".

#### Outside checkers

- `check` can also run Vale, Harper, or any tool that prints one problem per line, such as a spell checker. Only commands named in the config are run, without a shell, with the draft's path as the last argument.
- A checker may exit 0 or 1. It is stopped after 60 seconds, or past 64 MB of output. If it fails, `check` exits 2.
- Harper's suggestions are applied by `fix` only for the rules the profile names, and never one that drops a number or a "not".

#### How drafts are read

- Every command numbers the sentences the same way: S1, S2 and so on. Code, comments, tables, fold titles and the footer are left out.
- Inside an HTML block that starts at the left margin, GitHub shows text without Markdown. `check` still reads it, and `fix` leaves it alone.
- A draft is never run or fetched from. Control characters are replaced before anything from it is printed.
