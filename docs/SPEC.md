# Abel — Product Spec

Short product source of truth for the macOS app. Use this list to accept or cut MVP
features before implementation. Technical detail lives in `docs/architecture.md`
and intent plans under `docs/intents/`.

## What it is
Abel is a local macOS app that runs a Flutter app's whole release from one
window: see what's live, pick the next build number, build, upload, and follow
the release until it's out.

## Problem
Releasing a Flutter app with several flavors means juggling Play Console, App
Store Connect, TestFlight, the terminal and git. It's easy to lose track of
what's live where, reuse a build number, ship the wrong commit, or miss a
rejection.

## Who it's for
Flutter developers who ship their own apps to Google Play and the App Store
from a Mac. First dogfood user: Vitalii Zeienko, on flavored apps in one repo.

## Features (MVP)

Review each item. MVP means it ships in the first dogfood cut of the macOS app.

### Credentials and project setup
Store Play service-account JSON and App Store Connect API key material in the
macOS Keychain. Link a local Flutter repo; keep project and flavor metadata on
disk without secrets. Connection test before the dashboard is "set up".
Solves: one-time setup so store reads and uploads work locally.

### Projects and flavors
Pick a project folder; Abel detects flavors (or lets the user map missing ones).
Each flavor has Play package name, iOS bundle ID, Xcode scheme, Flutter flavor
flag, and marketing-version source. Several linked projects are fine; the UI is
per project, then per flavor.
Solves: no manual re-setup per release day for multi-flavor apps.

### Status dashboard
For each flavor, shows version and build on every Play track the API returns
(standard: internal, alpha, beta, production; custom tracks when present), plus
TestFlight and the App Store. Stale or failed fetches are visible; manual
refresh is available.
Solves: one place to see what's live where.

### Next build number
Computes the next shared build as max+1 across that flavor's Play version
codes, integer Apple builds, and local build. Writes the flavor's marketing
version with that build. Optionally commits and tags `v1.2.3` (off by default;
preview + confirm before write).
Solves: no rejected uploads from a reused build number, and git matches what
shipped.

### Pre-release checks
Before a build, warns about uncommitted changes, the wrong branch, or a version
that doesn't match the planned build. Warnings don't block the build.
Solves: shipping the wrong commit or version by accident.

### Build and upload
Runs local `flutter build appbundle` and/or `flutter build ipa` for the chosen
flavor and scheme, then uploads to Play test tracks and TestFlight, with the
build log streamed in the app. Production Play rollouts and App Review
submissions are separate, confirmed actions — not the default upload path.
Solves: the release happens in one window instead of a terminal plus two
consoles.

### Retry upload
If an upload fails, the built artifact is kept and the upload can be retried
with one click, without rebuilding.
Solves: losing 10–20 minutes to a rebuild after a network or API error.

### Promote between test tracks
Moves an uploaded build between Play test tracks (internal → alpha → beta)
without rebuilding. Production promotion stays deferred.
Solves: rebuilding just to change test tracks.

### Notifications
macOS notifications when TestFlight processing finishes, Play review completes,
a rollout changes, or a build is rejected. Clicking a notification focuses the
matching project and flavor.
Solves: no refreshing consoles to find out what happened.

### Release notes
Written by hand by default; optionally an AI draft from `git log` (OpenAI —
prefer Sign in with ChatGPT, else API key in Keychain), edited before it's sent
with the build. Only commit messages and tag metadata go to the model.
Solves: faster, consistent "What's new" text without losing control.

### Release history
A local log of every upload: flavor, version and build, commit, track, notes
and time, viewable in the app.
Solves: answering "what did we ship, and when?"

## Deferred
- Promoting to Play production and submitting for App Store review.
- External TestFlight testing and tester groups.
- Building all flavors in one go.
- Signing certificate, profile and API key expiry warnings.
- Crash and rating summary per version.
- Localized release notes beyond the locales already used on each store.
- Per-platform build-number drift warnings.
- Melos / multi-package workspaces.
- Local MCP server and CLI.
- Developer ID signing and notarization for distributing Abel itself.

## Non-goals
- Billing, teams, cloud sync, or hosted CI.
- Windows, Linux, or Mac App Store distribution of Abel (sandbox would block
  local builds).
- Store screenshots and listing metadata.
- Slack or email integrations (macOS notifications only).
- Sending source diffs, files, or credentials to an LLM.

## Product constraints
- Runs locally on macOS only (`dev.zeienko.abel`).
- App Sandbox off so Abel can spawn Flutter, git, Fastlane/`xcrun`, and read a
  user-chosen project folder.
- Store credentials and OpenAI tokens never leave the user's machine; Keychain
  only, never logs or crash reports.
