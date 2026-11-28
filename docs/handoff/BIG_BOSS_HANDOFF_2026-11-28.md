# القرآن الكريم — Big Boss Handoff
Snapshot: 2026-11-28. Source: repository README and open-PR listing inspected on this date; active HEAD/CI not independently certified.

## Canonical source
docs/PROGRESS.md; docs/QURAN_INTEGRITY.md; docs/MASTER_PLAN.md; PRs #34/#23.

## Observed baseline
README reports 604/604 verified source images and offline reader code; not an institutional certification.

## Execution sequence / acceptance
Never alter Quran text/images or use generated/OCR replacements. Recheck published source hashes and exact 604 pages; validate page order, index, visual self-recitation overlays, dual-page landscape, realistic page curl and offline controls; no audio/mic in v1; screenshot comparison and device tests; app.alquran.kareem with stable signer.

## Operational handoff rules
- Master functionality in a masterpiece app. Maximize meaningful tested work per batch; avoid repeated work and unnecessary builds.
- Before every continuation: fetch origin, inspect default branch and active PR heads, latest commits, Actions and existing plans; record exact SHA, branch, tests and remaining gates. Do not assume README reflects latest code. Never overwrite another active branch or merge competing PRs blindly.
- Recovery: clone the repository, inspect README and documented toolchain, check out the verified intended branch/commit, restore dependencies from lockfiles, run relevant focused tests, then build only at meaningful milestones. No final release without same-SHA evidence. Record exact commands, artifact hash, version, device acceptance, and rollback procedure.
- Secrets, credentials, keystores, personal data, private asset archives and private Drive URLs never belong in GitHub (including private archive). Recover from owner-controlled restricted Drive or configured secret manager; verify permissions, signer fingerprint and checksums without exposing secrets. Never change production identity or signing key silently.
- Update handoff after meaningful changes; mark implemented, CI-verified, device-verified and blocked separately. This document is an index/continuation supplement, not a replacement for detailed source plans. No builds or device tests were run as part of this handoff update.
