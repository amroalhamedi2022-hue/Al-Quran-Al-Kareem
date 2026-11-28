# Al-Quran Al-Kareem — Big Boss handoff

Snapshot 2026-11-28. Documentation only; README/open PR metadata reviewed, not full code audit or fresh CI/device certification.

## Product and constraints
Offline Quran reader; only approved King Fahd source and 604 page images, never alter text or OCR/generate it. Self-review visual overlay only; v1 excludes audio/mic/network; word meaning post-v1. Fixed production identity app.alquran.kareem.

## Observed development checkpoint
PR #34 28efac1404c7425ad1a6ca636b67c9a4434c4b9a visual source comparison; #23 5ad85338f3a72fb40c2d15805b2ae0096a40933c 240 rub index. README reports 604 images matching source and technical integrity (not institutional certification).

## Authoritative plans and evidence
docs/MASTER_PLAN.md; docs/PROGRESS.md; docs/QURAN_INTEGRITY.md; docs/RELEASE_SIGNING_AND_UPDATES.md.

## Execution sequence and acceptance
1. Verify authoritative archive and every page checksum before display. 2. Validate exact page order, landscape spreads, zoom/navigation/bookmarks and overlays against source. 3. Improve authentic paper curl and calm glass tools without changing original image; verify screenshots to original. 4. Device offline and readability tests, then stable signed APK; no unapproved new features.

## Build and test
.github/workflows/build-stable-signed-update.yml requires permanent signer and certificate; if not present stop distribution. Preview package is not production update.

## Resume procedure
Read AGENTS.md if present, original plans, current default branch, open PR heads/base/ancestry, exact SHA Actions and artifacts; compare against this snapshot. Choose newest compatible cumulative implementation, never overwrite newer changes. Record completed / remaining / blocked with exact commit and test evidence. Work in substantial nonduplicate batches; build at meaningful milestones, not each change. Before publishing, check package/version/signing continuity, licenses, offline/privacy policy and real-device acceptance where applicable. Do not infer completion from PR title or CI alone.

## Private handoff boundary
Owner-only material (keys, passwords, private data, ROMs, personal documents, original restricted assets) stays outside GitHub in access-restricted owner storage. Consult the private Big Boss Drive register. No secret values or private links are included here. If missing, record blocker; do not generate replacement keys for installed apps.

## Cross-project law
A lot of work to reach our goal as perfect as possible and as masterpiece as possible at best time. Master functionality in a masterpiece app. Evidence over claims; optimize time/cost; no duplicated work.
