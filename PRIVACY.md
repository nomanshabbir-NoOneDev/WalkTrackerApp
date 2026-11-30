# WalkTracker privacy policy

Last updated: 30 November 2026

WalkTracker is a free Android app for recording walks. This policy explains what the app
collects, where it goes, and how to delete it. The app has no ads, doesn't sell or share your
data, and doesn't track how you use it.

## On your phone

When you record a walk, the app saves its time, distance, steps, pace, calories, climb, and the
route with the time, speed and altitude at each point. It also saves your weight, daily goal
and settings. All of this stays on your phone.

Your phone's own backup (Android backup to your Google account) may include this data,
depending on your phone's settings.

## Permissions

- **Location:** used only while you record a walk, to draw the route and measure distance.
- **Physical activity:** counts your steps during a walk.
- **Notifications:** shows the walk in progress and a weekly summary.
- **Health Connect (optional, write only):** if you turn it on, your walks, steps, distance and
  calories are saved to Health Connect on your phone. The app doesn't read anything from it.

## Signing in with Google (optional)

You can use the app without an account. If you sign in with Google:

- **Your name, email address and Google profile picture** are shown in the app. No separate
  WalkTracker account is created.
- **Drive backup:** your walks, deletions and settings are saved to your own Google Drive, in a
  hidden folder that only WalkTracker can open. Nobody else, including the developer, can see it.

## Leaderboards (signed-in users)

- **Public board:** shows your first name and last initial (for example "Alex M."), your Google
  picture, and your distance, number of walks and walking time for today, this week, this month
  and all time, to everyone signed in to WalkTracker. It never shows your routes or where you
  walked. You can turn it off in the app, which takes your current rows off the public board.
- **Friends boards:** if you join one, your full name and your distance for today, this week,
  this month and all time are shown to the people who joined with the same code.
- Leaderboard data is stored on Cloudflare (Workers and D1), together with your Google account's
  ID so that only you can change your rows. To prove it's you, the app sends the server the sign-in
  token Google gave it, and the server checks it with Google. Cloudflare's
  [privacy policy](https://www.cloudflare.com/privacypolicy/) applies to that. Rows of past days,
  weeks and months are deleted automatically once the next one is over. Your all-time totals are
  kept until you use Delete my data.
- Before 29 November 2026 the leaderboards were stored in Google Firebase (Cloud Firestore and
  Firebase Authentication). That data is no longer used and will be deleted.

## Crash reports

If the app crashes, it sends a crash report to Google Firebase Crashlytics: what went wrong in
the code, your phone model, Android version, app version, and a random ID for this install. It
also counts app sessions to work out how often the app crashes. Crash reports don't include your
walks, routes, location, name or email address. They're sent only after you agree to this policy.

## Maps

The map of a walk is drawn with Google Maps, which loads map images from Google. Google's
[privacy policy](https://policies.google.com/privacy) applies to that.

## Deleting your data

- **Delete my data** on the Profile page deletes your Drive backup and your rows on every
  leaderboard, then signs you out.
- Walks on your phone stay until you delete them in History or uninstall the app.
- Crash reports are kept by Firebase Crashlytics for 90 days.

## Children

WalkTracker isn't meant for children under 13.

## Update check

About twice a day the app asks GitHub, where WalkTracker is published, for the newest version
number, so Home can tell you when an update is out. Nothing about you or your walks is sent; like
any website, GitHub sees your IP address. GitHub's
[privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
applies to that.

## Changes and contact

If this policy changes, the new version will be posted here with a new date, and the app will
ask you to agree again. Questions? Open an issue on this repository's
[Issues](https://github.com/nomanshabbir-NoOneDev/WalkTrackerApp/issues) page.
