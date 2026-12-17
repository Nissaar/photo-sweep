# AGENTS.md: Photo Sweep (Nextcloud app + Android app; folder name `nextcloud-cleaner`, GitHub repo `photo-sweep`)

Briefing for an AI assistant opening this repo (written 2026-12-17). If code and this file disagree, the code wins; fix this file in the same change.

## Start here
- **What it is:** go through a Nextcloud photo library one photo at a time, month by month, keeping or deleting each one (deletions go to the Nextcloud trash). Nothing leaves the user's server. Counterpart of `Nissaar/google-photos-cleaner`.
- **Stack / layout:** Nextcloud server app: PHP in `lib/`, `appinfo/`, `templates/`, front end in `src/` (webpack), tests in `tests/`; Android app in `android/`; store metadata in `fastlane/`; small public site in `site/` (landing and privacy pages, `deploy.sh`); `docs/PUBLISHING.md` and `docs/ANDROID-PUBLISHING.md` for releases; `Makefile` builds the app package (`make package`).
- This repo is one of the owner's homelab projects (GitHub `Nissaar/<name>`). The whole homelab is documented in the private repo `Nissaar/self-hosted` (`AGENTS.md` root map, `docs/ARCHITECTURE.md`, `docs/OPERATIONS.md`); you do not need it to work here.
- **Checks before a PR (CI runs the same):** PHP: `php -l`, `composer run cs:check`, `composer run psalm`, `composer run test:unit`; JS: `npm run lint` and `npm run build`; Android: `./gradlew testDebugUnitTest lintDebug assembleDebug` (workflows `CI`, `Android`, `Security`).
- **Every release needs short plain notes**: a new top section in `CHANGELOG.md` (it feeds the GitHub release page and the in-app "What's new") and, for Android, a file in `fastlane/metadata/android/en-US/changelogs/`. Latest: 1.0.7 (Nextcloud 35 compatibility).
- Check each Nextcloud major for compatibility (`appinfo/info.xml` version range) before the owner upgrades their server.

## Rules (always)
- **No private details in this public repo or its PRs**: no server IPs or hostnames, SSH details, env-file paths, tokens, DSNs, recovery codes, tailnet names. Use placeholders. Real values live outside git.
- Stage files by name (`git status --short` first, never `git add -A`); no signature or attribution lines in commits, PRs or release notes; keep commit titles plain.
- Everything must stay free: no new paid service, no new hosted dependency without the owner's say.
- Floating image tags are the owner's decision (no pinning).
- Docs change in the same PR as the code: this file and `README.md` must stay true.
- `Mirror to GitLab` may show red: GitLab refuses the force-push to its protected branch. It says nothing about your change; do not "fix" it in code.
