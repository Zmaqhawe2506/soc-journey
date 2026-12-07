# Lab 04 · Threat hunt: hidden programs in my home folder

**Date:** 6 December 2026 · **Host:** my laptop · Every command here only **reads**; nothing was changed.

## The blind spot I found first
`file ./*` skipped every hidden file, because `*` doesn't match names starting with a dot, and dot-folders (`.bashrc`, `.ssh`, `.config`) are exactly where attackers hide things.
**Fix:** `file ./.* ./*`. `ls -la` always shows hidden files.

## Trust contents, not names
`file` ignores the file name and reads the **contents**. The red flag is a mismatch, such as `notes.txt: ELF 64-bit executable`, which is a program pretending to be a document. **ELF** is the format of Linux programs.

Result for my home folder: **clean.** Text was text, folders were folders, archives were archives. One near-miss name (`.nmp-global`, looks like a typo of `.npm-global`) was traced to my own setup the same day. A name that is *almost* right always deserves a second look.

## Hunting across everything
```bash
find ~ -type f -not -path "*/venv/*" -not -path "*/.nvm/*" -not -path "*/.vscode*" \
  -not -path "*/.cache/*" -not -path "*/snap/*" -not -path "*/.local/*" \
  -exec file {} + 2>/dev/null | grep ELF
```
| Part | What it does |
|---|---|
| `find ~ -type f` | Every file under my home folder |
| `-not -path …` | Skip folders where programs are expected, so real finds aren't buried |
| `-exec file {} +` | Run `file` on everything found, in batches (fast) |
| `2>/dev/null` | Hide "Permission denied" noise |
| `grep ELF` | Keep only Linux programs |

## What it found: 49 ELF files, all explained
| Where | What it is | Verdict |
|---|---|---|
| A web project's `node_modules/` (6 files) | Native build tools (lightningcss, tailwind oxide, next-swc, sharp) | Benign: expected dependencies |
| Old Firefox profile data | OpenH264 video codec plugin | Benign (old data, can be deleted) |
| `Downloads/` (3 copies) | Printer/scanner driver installer | Benign: identical copies (matching BuildIDs) |

## Proving one finding (supply chain)
- `npm ls lightningcss` showed *why* it's there: Tailwind CSS depends on it.
- In `package-lock.json`, `resolved` showed it came from the official npm registry, and `integrity` holds a **SHA-512 hash**. npm refuses to install a package whose download doesn't match that hash.

## Mistake I made: never run a file to check it
I typed a `.node` file's path on its own, which tells bash to **run** it. It failed safely ("Permission denied"), but running an unknown file is the one thing an analyst never does. Inspect with `file`, `sha256sum`, `strings` and `ls -l`, never with `./thefile`.

## If something had appeared
Where is it? Did I install it? What does `sha256sum` give (search it on VirusTotal)? Is anything running it (`ps aux | grep NAME`)? **Don't delete it first**: evidence matters.

## Ticket
```text
ALERT    49 ELF files outside system folders in my home directory
CHECKED  file, npm ls, package-lock integrity, BuildID comparison
FINDING  All from my own installs: web project deps, Firefox codec, printer driver (3 copies)
VERDICT  Benign. No malware found
FOLLOW   npm audit on the web project (see [Lab 05](05-dependency-patching.md)); remove duplicate driver downloads
