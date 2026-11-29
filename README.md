# WalkTracker

WalkTracker is a free Android app that records your walks. It uses GPS and your phone's step
counter to show each walk as a map, splits and stats. You can back your walks up to your own
Google Drive and race friends on weekly leaderboards. There are no ads and no subscriptions.

## Download

**[Download the latest version](https://github.com/nomanshabbir-NoOneDev/WalkTrackerApp/releases/latest)**
and tap `WalkTracker-v2.N.apk` under **Assets**.

Older versions are on the [Releases](https://github.com/nomanshabbir-NoOneDev/WalkTrackerApp/releases)
page, and [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

### Installing

1. Open the downloaded APK on your phone.
2. If Android asks, allow your browser or file manager to install unknown apps.
3. Tap **Install**.

When a new version is out, Home shows an **Update available** card; tap it to download the new APK,
then install it over the old one. Your walks stay where they are.

Needs Android 8.0 or newer.

## Features

### Recording a walk
- Tracks time, distance, steps, pace, calories, climb and your route.
- GPS only counts movement right after a step, so drifting GPS doesn't add distance while
  you stand still.
- Pauses itself when you stop and carries on when you walk again.
- Says your progress out loud every kilometre, turning your music down while it speaks.
- Start a walk from the Quick Settings tile in your notification shade.
- Your walk is saved every few seconds. If the app closes, the walk comes back paused.

### After a walk
- See your route on a map, or on a spinning 3D board.
- Kilometre splits and a speed chart.
- Walk laps of a loop and the app counts them exactly, stacked as a coil you can spread out.
- Make a share card image of a walk.
- Export a walk as a GPX file. You can hide the first and last 200 m to keep your home private.

### Home and History
- A daily goal ring and a streak.
- A chart of your week and your personal bests.
- A weekly summary notification on Sunday evenings.

### Leaderboards (needs sign-in)
- **Public board:** this week's distance for everyone signed in, with a podium for the top
  three and badges for the top 10, 100 and 1000. You can turn this off.
- **Friends boards:** private boards you join with a 6-character code.
- Pull down to refresh.

### More
- Sync walks to Health Connect.
- Export all your walks to a file and import them again, for example on a new phone.
- Calibrate your step length and distance with a walk where you count the steps.

## Signing in is optional

When you first open the app you can sign in with Google or keep using it offline. Everything
except the leaderboards works without an account.

When you sign in:
- Your walks are backed up to your own Google Drive, in a hidden app folder that only
  WalkTracker can read. Each sync merges the backup with the walks on your phone.
- Your Google name and picture appear on Home and Profile.
- The Board tab appears.

## Your privacy

- Your walks and routes are kept on your phone. When you sign in, a copy is also backed up to
  your own Google Drive.
- The **public board** shows your first name and last initial (for example "Alex M."), your
  Google picture, and this week's distance, number of walks and walking time. It never shows
  your routes. You can turn the public board off in the app.
- **Friends boards** show your full name and this week's distance to the people who joined
  with the same code.
- If the app crashes, a crash report (no walks, location, name or email) goes to Firebase
  Crashlytics, after you agree to the privacy policy.
- **Delete my data** on the Profile page removes your Drive backup, leaderboard rows and account.

The full [privacy policy](PRIVACY.md) explains what is stored where, and how to delete it.

## Permissions

| Permission | Why |
| --- | --- |
| Location | Draws your route and measures distance while you walk |
| Physical activity | Counts your steps |
| Notifications | Shows the walk in progress, and the weekly summary |
| Health Connect (write only) | Saves your walks, steps, distance and calories to Health Connect, if you turn it on |
| Internet | Drive backup and leaderboards |
