# Privacy

furbish has no network, no telemetry and no logs. It reads what you give it and writes only what you ask it to. This page lists what it reads and writes, so you can check it yourself.

## What it reads

- the draft you name on the command line
- your config: `$FURBISH_CONFIG`, else `$XDG_CONFIG_HOME/furbish/config.toml`, else `~/.config/furbish/config.toml`
- your pull request and issue templates, only if your config names them (`pr_template` and `issue_template`)
- its own `data/` folder, which holds the word lists
- an outside checker, only if your config names it. It is a program on your machine and does whatever that program does.

## What it writes

- only the draft, and only with `--write`. To keep a half-written draft from ever replacing the real one, it writes the new text to a short-lived temporary file in the draft's own folder, then renames that file over the draft. A draft that is a symlink is changed where the link points, and a read-only draft or a hard-linked one is refused
- nothing else: no cache, no log file, no record of the drafts it checked

## Turning it down

Nothing needs a key, an account or a connection. furbish itself never sends a draft or its config anywhere.
