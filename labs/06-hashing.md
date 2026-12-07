# Lab 06 · Hashing: proving integrity

**Date:** 6 December 2026 · **Host:** my laptop

## What I tested
```bash
echo "R1500"  | sha256sum
echo "R15000" | sha256sum
echo -n "R1500" | sha256sum
```

## What I saw
- **One extra character changes everything.** "R1500" and "R15000" produce completely different hashes, not similar ones. That's the **avalanche effect**.
- **Same input, same hash, every time.** Hashing is deterministic, so anyone can check it.
- **Fixed length.** SHA-256 always gives 64 hex characters, whether the input is 5 characters or a 5 GB file.
- **`echo` adds a hidden newline.** `echo "R1500"` and `echo -n "R1500"` give different hashes, because the first one is really hashing "R1500\n". The tiniest difference counts.

## Why this matters
- **Integrity:** if someone changes an invoice amount from R1500 to R15000, the hash no longer matches. The change is proven, not guessed.
- **Downloads and packages:** `package-lock.json` stores a SHA-512 hash for every package, and npm refuses a download that doesn't match (see [Lab 04](04-threat-hunt-home-folder.md)).
- **Threat hunting:** the hash of a suspicious file can be searched on VirusTotal without running or uploading the file.
- **One-way:** you can't get the input back from a hash. That's why it's used for integrity checks and password storage, not encryption.

**Security+ link:** 1.4 (cryptographic solutions: hashing, integrity).
