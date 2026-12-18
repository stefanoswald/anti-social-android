# Anti-Social for Android

Notes for Claude Code sessions. `README.md` explains what the app does and how each rule works. Read it first.

## Working with Stefan
- Stefan is the owner. He made this version to share with friends who use Android. He is not a full-time developer. Do the work, then report the result in a few plain sentences.
- Writing rules: semi-formal, short sentences, eighth-grade words. No em dashes. No semicolons.

## The point of the app
- It allows everything except doomscrolling. One video is fine. A second video that starts by itself, or with one easy tap, is never fine.
- It has the same five tabs and the same rules as the iPhone app, `stefanoswald/anti-social-ios`. The same change usually belongs in both, and the rules here must pass the same checks as the iPhone app's.

## Build and release
- Every push to `main` runs `.github/workflows/build-apk.yml`. It builds the APK and replaces the "latest" release that friends download. So a push to `main` is a release. Ask Stefan first.
- For a change that should not make a new release, such as notes, put `[skip ci]` in the commit message.
- To build by hand: `./gradlew assembleDebug` with JDK 17. Every build is signed with `app/debug.keystore`, which is kept in the repo on purpose so updates install over each other.
- Stefan has his own Android phone for testing.

## Status
- Last change, Nov 3, 2026: profiles open on a tap, one video at a time, and a guard for the Marketplace jump.
- His feedback just before that: starting a second video was too easy, and Marketplace jumped back to the top after about 8 listings. Ask him whether both are fixed now.

## Public repo
- Never commit account names, passwords, cookies, message text or anything personal.
