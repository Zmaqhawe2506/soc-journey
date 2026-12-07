# Lab 05 · Patching a web app: when the fix breaks the build

**Date:** 6 December 2026 · **System:** a client's Next.js website that I build and maintain (client not named)

## Triage: not all "critical" is equal
`npm audit` reported 9 vulnerabilities:

| Package | Severity | Real risk for this site |
|---|---|---|
| cross-spawn | **Critical** | Low: command injection on **Windows** only, in a build tool. I build on Linux |
| minimatch | Moderate | Low: denial of service in a dev-only code checker |
| next 16.0.0–16.4.4 | Moderate | **Highest:** this is the framework the live site runs on (cache poisoning, image optimisation bypass, cookie exposure) |

**Lesson:** the severity label is the base score. Real priority depends on the environment (Security+ 4.3). A Windows-only flaw in a build tool matters less than a "moderate" flaw in the framework serving customers.

## What happened
| # | Command | Result |
|---|---|---|
| 1 | `npm audit fix` | Fixed cross-spawn and minimatch, and also updated the animation library |
| 2 | `npm install next@16.5.0` | Deliberate framework upgrade (not `--force`) |
| 3 | `npm audit` | **found 0 vulnerabilities** |
| 4 | `npm run build` | **Failed:** 6 TypeScript errors |
| 5 | `grep -n "ease" Hero.tsx` | One shared animation setting was the root cause |
| 6 | Added `as const` | A two-word, targeted fix |
| 7 | `npm run build` | **Passed** |

## The error
```text
Hero.tsx(81,13): error TS2322 ... Types of property 'ease' are incompatible.
  Type 'number[]' is not assignable to type 'Easing'
```
The updated animation library became stricter: an easing curve must be *exactly* 4 numbers. TypeScript saw `[0.22, 1, 0.36, 1]` as "a list of numbers of any length". Adding `as const` tells it the list is fixed. The animation itself didn't change.

The error pointed at line 81 (where the value was **used**), but the cause was line 32 (where it was **defined**). Errors often point at the symptom, not the cause.

## The gap I found: no baseline
My rollback plan was `git checkout package.json package-lock.json`, but the project folder had never been a git repository, so there was no undo button the whole time.
**Fix:** `git init`, a `.gitignore` that excludes `node_modules/`, `.next/`, `out/` and **`.env*` (secrets)**, then a first commit of the known-good state.

## Change ticket
```text
CHANGE   Patch web app dependencies (follow-up from home folder hunt)
DONE     npm audit fix; next@16.5.0 -> 0 vulnerabilities
BROKE    animation library update: 6 TS2322 errors (ease types)
FIX      ease: [0.22, 1, 0.36, 1] as const
TEST     npm run build: passed, 2 static routes
GAP      No git history = no rollback. Fix: git init + baseline commit
NEXT     Confirm deployment method, then upload
```

## Security+ mapping
| What I did | Concept |
|---|---|
| `npm audit` | Vulnerability scanning, supply-chain risk |
| Ranked "moderate" above "critical" | Prioritising by environment |
| Built and tested before uploading | Change management: testing and impact analysis |
| Rollback plan (then found it missing) | Backout plan |
| `git init` and a first commit | Version control, configuration baseline |
| `.env` kept out of git | Protecting secrets |

**Real-world version:** patch → test → fix → deploy, with the rollback plan written down first. Never patch straight into production.
