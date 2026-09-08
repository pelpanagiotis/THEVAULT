---
title: Unified Mobile CI/CD Pipeline
tags:
  - mobile
  - ci-cd
  - react-native
  - infrastructure
status: in-progress
created: 2026-07-30
aliases:
  - Mobile Pipeline
  - mobile-platform
---

# Unified Mobile CI/CD Pipeline

> [!abstract] Concept
> A single, horizontal pipeline shared across **all** company React Native apps, so pipeline logic is written once and every app benefits. Each app repo stays thin — it only *calls* a central set of reusable GitHub Actions workflows rather than owning its own CI/CD code.

**Stack decisions**

| Decision | Choice |
|---|---|
| CI/CD platform | GitHub Actions |
| Repo structure | Multi-repo (one repo per app) + central `mobile-platform` repo |
| App framework | Expo / React Native |
| Build method | Native (Gradle + Xcode), **not** EAS Build |
| Environments | Dev → QA → Production |

---

## Why not EAS Build

> [!warning] Cost driver
> EAS Build's free tier is 15 Android + 15 iOS builds/month, then $1–4/build or a $19–199/mo plan. Running a Dev build on every PR across multiple apps blows past that quickly.

> [!success] Decision
> Build natively on GitHub-hosted runners instead. Cost becomes GitHub Actions minutes rather than per-build fees — cheaper at our expected volume.
>
> **Tradeoff to watch:** macOS runners (needed for iOS) consume Actions minutes at **10x** the Linux rate, so iOS build volume is the thing to monitor.

We keep the Expo SDK and libraries as normal — only the *build service* is removed, replaced by Gradle/Xcode running directly in CI, orchestrated by **Fastlane**.

---

## Architecture at a glance

```
Pull request        → Dev build (GitHub Environment: dev)
                       lint + typecheck + unit tests
                       Android debug apk + iOS dev-signed ipa
                       → Firebase App Distribution

Merge to release/qa → QA build (GitHub Environment: qa)
                       Android release apk + iOS ad-hoc ipa
                       → Firebase App Distribution
                       → (planned) Maestro e2e suite

Manual approval      → Production build (GitHub Environment: production)
→ merge to main        Android release aab + iOS app-store ipa
                       → Play Console (internal track) / TestFlight
```

> [!info] Approval gate
> The production approval gate is enforced by **GitHub Environment required reviewers**, not custom workflow code — visible and auditable in the GitHub UI.

---

## Repo layout

> [!example]- `mobile-platform` (central repo) — click to expand
> ```
> .github/
>   actions/
>     setup-js/         checkout + node + npm ci
>     setup-android/     JDK + fastlane (Android SDK ships on ubuntu-latest)
>     setup-ios/         Ruby/fastlane + CocoaPods (Xcode ships on macos-14)
>   workflows/
>     mobile-ci.yml             lint, typecheck, unit tests
>     mobile-build-android.yml  Gradle/Fastlane signed build, per environment
>     mobile-build-ios.yml      Xcode/Fastlane signed build, per environment
>     mobile-distribute.yml     Firebase App Distribution (Dev/QA)
>     mobile-submit.yml         Play Store / App Store submission (Production)
> templates/app-repo-workflows/
>   dev.yml, qa.yml, production.yml   → copied into each app repo
>   fastlane/android/Fastfile, Appfile
>   fastlane/ios/Fastfile, Appfile
>   Gemfile
> ```

> [!example]- Each app repo — click to expand
> Copies in the three caller workflows + fastlane templates, and needs real `android/` and `ios/` native folders committed (generated once via `npx expo prebuild`).

---

## Signing

- **Android** — one release keystore per app, stored base64-encoded as a GitHub secret, decoded at build time.
- **iOS** — [fastlane match](https://docs.fastlane.tools/actions/match/): certs/profiles live encrypted in a private git repo, pulled read-only in CI.
- **Store auth** — App Store Connect API key (production submission), Google Play service account JSON (production submission).

> [!danger] Never commit
> Keystores, `.p12` certs, provisioning profiles, and service account JSON must only ever live as GitHub Environment secrets — never in the repo, even encrypted at rest in a "private" folder.

---

## Environment reference

| Environment | Branch | Android output | iOS export | Distribution |
|---|---|---|---|---|
| Dev | any PR branch | debug apk | development | Firebase App Distribution |
| QA | `release/qa` | release apk | ad-hoc | Firebase App Distribution |
| Production | `main` | release aab | app-store | Play Console (internal track) / TestFlight |

---

## Status

> [!success] Done
> - [x] Overall architecture decided (central repo + reusable workflows)
> - [x] Reusable workflows scaffolded: CI, Android build, iOS build, distribute, submit
> - [x] Fastlane Fastfile/Appfile templates for Android and iOS
> - [x] Caller workflow templates (dev/qa/production) for app repos
> - [x] Signing strategy defined (keystore secret + fastlane match)
> - [x] README with onboarding steps written

> [!todo] Infrastructure setup
> - [ ] Create the `mobile-platform` repo in the org (or use the org's `.github` special repo) and push the scaffold
> - [ ] Replace `your-org/mobile-platform` placeholder in all `uses:` references with the real org/repo path
> - [ ] Set up the fastlane-match private repo for iOS certificate storage
> - [ ] Create a Firebase project + apps for Dev/QA distribution, generate service account JSON
> - [ ] Set up Google Play service account + API access for `fastlane supply`
> - [ ] Generate App Store Connect API key for `fastlane deliver`/`pilot`

> [!todo] Per app repo (repeat for each app)
> - [ ] Run `npx expo prebuild`, commit `android/` and `ios/` folders
> - [ ] Copy caller workflows (`dev.yml`, `qa.yml`, `production.yml`) into `.github/workflows/`
> - [ ] Copy fastlane templates into `android/fastlane/` and `ios/fastlane/`; update `package_name` / `app_identifier` / Xcode `scheme`
> - [ ] Create `dev`, `qa`, `production` GitHub Environments; add required reviewers on `production`
> - [ ] Add signing + distribution secrets to each Environment
> - [ ] Generate release keystore for the app, base64-encode, store as secret
> - [ ] Open a test PR to confirm the Dev pipeline runs end to end

> [!todo] Pipeline features not yet built
> - [ ] **Maestro e2e suite** — run after QA build, gate promotion to Production
> - [ ] **Version/build-number bumping automation** — currently manual in `build.gradle` / `Info.plist`
> - [ ] **OTA updates** — EAS Update is gone; decide between self-hosted CodePush, a paid alternative, or skipping OTA and relying on store review cadence
> - [ ] Slack/notification integration for build and submission status
> - [ ] Decide whether Production Android track starts at `internal` and is promoted manually, or ships straight to `production` track

> [!question] Open questions
> - How many apps are we onboarding, and in what order? (affects whether to batch the per-app setup work)
> - Who owns the fastlane-match repo and its passphrase rotation?
> - Do we want OTA updates at all, or is store-review cadence acceptable for this org?