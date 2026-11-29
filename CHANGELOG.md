## v2.56 (2026-11-29)

- Board summary every 6 hours from midnight PKT; phones accept a summary up to 8 hours old
- Plan: shrunk build, Delete my data and packed-walk restore checked on the Moto
- Ask new and existing users to agree to the privacy policy before using the app
- Board summary job: one read per board open, old weeks deleted, and a 30 km/h average cap against made-up distances
- Add Delete my data: removes the Drive backup, every leaderboard row and the Firebase account, then signs out
- Delta-code routes, point details and speeds in Drive walk files: a one-hour walk drops from 96 KB to 19 KB
- Shrink the release APK from 50 MB to 20 MB: R8, resource shrinking, and phone ABIs only
- Add Crashlytics crash reports, switched off until the user agrees to the privacy policy
- Fix the three lint errors: read the locale through Compose, and mark the tile's old-Android path
- Log what each Drive sync moved, and note the per-walk backup phone check
- Back up each walk as its own gzipped Drive file, so a sync moves only new walks instead of the whole history
- Read 25 public board rows instead of 100 and reuse them for 5 minutes, to stay inside the free Firestore quota
- Put the version in the public APK's file name

## v2.43 (2026-11-29)

- Publish only on a push to main, with no manual runs
- Name releases v2.<commit count> and show that version in the app
- Publish the APK and changelog to the public WalkTrackerApp repo on every main build

## v2.41 (2026-11-29)

- Publish the APK and changelog to the public WalkTrackerApp repo on every main build

