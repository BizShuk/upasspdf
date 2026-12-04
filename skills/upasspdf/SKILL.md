---
name: upasspdf
description: Use when removing the open password from PDFs (bank / insurance e-statements) with the `upasspdf` CLI — batch decrypt per configured entity (`upasspdf run`), one-off folder decrypt with a password, adding an entity or password to ~/.config/upasspdf, or other qpdf-backed PDF operations (encrypt, compress, linearize, rotate, merge, split, check, info). Triggers on: "解密 PDF", "移除 PDF 密碼", "對帳單解密", "unlock bank statement", "remove pdf password", "upasspdf", "merge pdf", "split pdf", "rotate pdf", "壓縮 PDF".
metadata:
    source: https://github.com/bizshuk/upasspdf
---

# upasspdf

## Overview

Go CLI that removes the PDF open password `in place`: same filename, same
folder, original mtime kept. Engine is `qpdf` (external, must be on PATH).
Re-running is idempotent: unencrypted files are skipped.

Prerequisites: `brew install qpdf`, then `npm run install` inside the repo
(go install + seeds `~/.config/upasspdf/{settings.json,.env}`).
`qpdf: not found` → every file fails; install qpdf first.

## Entity Batch Decrypt

`~/.config/upasspdf/settings.json` holds one entry per institution:

| Field | Meaning |
| --- | --- |
| `name` | Entity id, selected by `run -e <name>` |
| `root_dir` | Folder (supports `~`), not recursive |
| `filename` | Glob, default `*.pdf`; split one folder into several entities when passwords differ |
| `password_env` | Env var name that holds the password |

Passwords live in `~/.config/upasspdf/.env` (or OS env), never in settings.json.

```bash
upasspdf config --file .env --update UPASSPDF_TW_ID=<id>   # set a password
upasspdf run --dry-run            # list encrypted files per entity
upasspdf run                      # decrypt all entities
upasspdf run -e <name>            # one entity
```

- An entity whose password env is unset only lists files; it is not a failure.
- Any decrypt failure (wrong password, corrupt file) → exit code 1, original untouched.
- `upasspdf config` with no flags prints merged keys and the file each came from.

## Manual Decrypt

```bash
upasspdf decrypt -d <dir> -p <password> [-f "*_Estatement_*.pdf"] [--dry-run]
```

## Other PDF Operations

In-place (keeps mtime and permissions): `encrypt`, `compress`, `linearize`, `rotate`.
Producing new files: `merge`, `split`.

```bash
upasspdf encrypt a.pdf -p <pw> [--owner-password <pw>] [--bits 256]
upasspdf compress a.pdf b.pdf
upasspdf linearize a.pdf
upasspdf rotate a.pdf --spec +90          # +90, -90, 180:1-3
upasspdf merge a.pdf b.pdf -o merged.pdf
upasspdf split merged.pdf -o "part-%d.pdf" -n 1
upasspdf check a.pdf
upasspdf info a.pdf [--json]
```

## Scheduling

The daily job is `Unlock Bank Statement PDF - Daily` in
`~/projects/default/ecosystem.config.js` (pm2, `optional: true`, paused by default).
Inspect runs with the `pm2` skill.

## Common Mistakes

- Passing a password on the command line in shared logs: prefer `.env` + `run`.
- Expecting recursion: only the top level of `root_dir` / `--dir` is scanned.
- Running in-place ops without a backup when the original must be kept.
