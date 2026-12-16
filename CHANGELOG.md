# Changelog

Short notes on what changed for people using Photo Sweep. The newest version goes
first, and its section is what the release page and the in-app "What's new" show.
Android has its own, in `fastlane/metadata/android/en-US/changelogs/`.

## [1.0.7] - 2026-12-16

- Works with Nextcloud 35.
- No other changes: everything behaves as in 1.0.6.

## [1.0.6] - 2026-10-20

- Undo now sits between Delete and Keep, with the photo's name and folder, so you can
  see where it lives before you decide.
- A "What's new" note appears once after each update.

## [1.0.5] - 2026-10-19

- Deleting a long list no longer times out. Photos are sent 25 at a time and
  progress is shown, so two thousand photos go through in one tap.
- A batch that is interrupted is retried, and anything that did not go through
  stays on the list to try again.

## [1.0.4] - 2026-09-28

- Confirming deletes only the photos on screen, and a delete that cannot go to the
  trash asks first.
- Sizes and dates follow your Nextcloud language and time zone.
