# Investigation: current Luopan app and ziwei account

Mode: Explanation.

This report records the state on 2026-12-30. The Android repository is public. The ziwei repository is private. This report publishes only the account interface that a mobile client needs.

## Overview

The repository already contains a Kotlin compass app. The app shows a modern compass, a luopan dial, calibration, true north, and bearing history. The app has no sign-in. The manifest does not declare `INTERNET`.

The ziwei site at `https://ziwei.yiji.studio` signs a user in with a Google account. The server keeps a session cookie. The same account can later serve the Android app. The current server has no mobile token route.

This plan run does not change product code. Kane Ho must review the plan before a build starts.

## Key concepts

- Luopan: a traditional Chinese compass dial with concentric rings.
- True north: magnetic heading plus declination from the World Magnetic Model.
- Session cookie: the current ziwei sign-in token. The browser stores it. The cookie name is `ziwei_session`.
- Mobile token: a proposed Android credential. The current server does not issue this token.
- PKCE: a proof that the app that starts sign-in is the app that finishes sign-in.

## Current Android app

### What works in the source

The launcher activity is `CompassActivity`. Evidence: `app/src/main/AndroidManifest.xml` lines 28-36. Label: read in the code.

The app name is `易機閣－專用羅盤`. Evidence: `app/src/main/res/values/strings.xml` line 3. Label: read in the code.

The package name is `com.luopan.compass`. The version name is `1.0.0-phase1`. Evidence: `app/build.gradle.kts` lines 12-16. Label: read in the code.

The bottom tabs are Modern, Luopan, and History. Evidence: `app/src/main/res/layout/activity_compass.xml` lines 40-54. Label: read in the code.

The About screen opens from the toolbar. It links to `https://yiji.studio`. Evidence: `app/src/main/java/com/luopan/compass/ui/AboutFragment.kt` lines 30-40. Label: read in the code.

### Sensors, calibration, and north

`SensorLayer` reads the uncalibrated magnetometer, the accelerometer, the gyroscope, and the rotation vector. Evidence: `app/src/main/java/com/luopan/compass/sensor/SensorLayer.kt` lines 16-43. Label: read in the code.

`FusionEngine` uses a Madgwick filter. Evidence: `app/src/main/java/com/luopan/compass/fusion/FusionEngine.kt` lines 7-39. Label: read in the code.

`CalibrationEngine` fits an ellipsoid. It needs at least 9 samples. Evidence: `app/src/main/java/com/luopan/compass/calibration/CalibrationEngine.kt` lines 26-30. Label: read in the code.

True north uses bundled WMM2025 coefficients. Evidence: `app/src/main/res/raw/wmm2025_cof.txt` lines 1-5 and `app/src/main/java/com/luopan/compass/magnetic/Wmm2025Model.kt` lines 32-34. Label: read in the code.

The user can switch magnetic north and true north. Evidence: `app/src/main/java/com/luopan/compass/ui/NorthTypeEngine.kt` lines 28-40. Label: read in the code.

### Luopan rings

The drawn dial has five rings: 天池, 後天八卦, 十二地支, 二十四山, and 六十分金. Evidence: `app/src/main/java/com/luopan/compass/ui/LuopanView.kt` lines 137-142. Label: read in the code.

Ring 2 uses the Later Heaven arrangement. Index 4 is 離 at south. Evidence: `app/src/main/java/com/luopan/compass/luopan/RingLabelProvider.kt` lines 26-34 and `app/src/test/java/com/luopan/compass/luopan/RingLabelProviderTest.kt` lines 30-34. Label: read in the code.

The Phase 3 requirement asks for six rings. Ring 2 in that requirement is 先天八卦. Evidence: `docs/luopan-compass/p3-luopan-mode/REQ-luopan-p3-luopan-mode.md` lines 19 and 86-89. Label: quoted from the record.

Property PROP-01-014 requires 乾 at south on the Earlier Heaven ring. Evidence: `docs/luopan-compass/p3-luopan-mode/PROPERTIES-luopan-p3-luopan-mode.md` lines 188-196. Label: quoted from the record.

The current tests expect 離 at south on Ring 2. The code and the Phase 3 property do not agree. Label: inferred from the two records above.

The source has no 九星 ring. A search for 九星 in the repository found no match. Label: measured.

坐向 lock exists. Evidence: `app/src/main/java/com/luopan/compass/luopan/ZuoXiangLock.kt` lines 1-24. Label: read in the code.

Phase 5 sighting mode has a requirement file and no later specification files. Evidence: `docs/luopan-compass/p5-sighting-polish/REQ-luopan-p5-sighting-polish.md`. Label: read in the code.

### Network rule

REQ-NFR-05 requires offline operation for core compass features. Evidence: `docs/luopan-compass/REQ-luopan-compass.md` lines 1321-1326. Label: quoted from the record.

The lint rule `NoInternetPermission` reports an error when the manifest declares `INTERNET`. Evidence: `lint/src/main/java/com/luopan/compass/lint/NoInternetPermissionCheck.kt` lines 14-30. Label: read in the code.

Account sign-in needs network access. The current lint rule conflicts with that need. Label: inferred.

### Build, tests, and CI

This run installed JDK 17 and Android SDK Platform 35. The command `./gradlew :app:testDebugUnitTest :app:assembleDebug --no-daemon` finished with `BUILD SUCCESSFUL`. Label: measured.

The unit test reports show 722 tests, 0 failures, 0 errors, and 0 skipped. Label: measured.

The debug APK size is 18M. Label: measured.

GitHub Actions run 51837029528 on `main` failed. The step `Set up Android SDK` failed. The log contains `Failed to find package 'tools'`. The unit test step was skipped. Evidence: workflow run 51837029528. Label: measured.

This virtual machine has no `/dev/kvm`. An Android emulator did not run. The plan uses reconstructed screen drawings and a public ziwei screenshot. Label: measured.

## Ziwei account system

This run read the private repository `ohenak/yijing.ai`. The first clone failed because the virtual machine token did not include that repository. After access was granted, the clone succeeded. Label: measured.

### Sign-in today

The public page shows Google sign-in. The heading is 登入易機閣. Evidence: `https://ziwei.yiji.studio/` fetched on 2026-12-30. Label: measured.

The page control is a link to `/api/analysis/auth/start`. Evidence: `web/frontend/src/ui/SignIn.tsx` line 46 in the private repository. Label: read in the code.

The server uses Google OpenID Connect with authorization code and PKCE. Evidence: `web/backend/server/auth/oidc.ts` lines 1-3 and 118-126. Label: read in the code.

The callback path is `/api/analysis/auth/callback`. Evidence: `web/backend/server/auth-routes.ts` lines 15-16. Label: read in the code.

A successful callback sets the session cookie. The cookie is HttpOnly and SameSite=Lax. The lifetime is 7 days. Evidence: `web/backend/server/auth/session.ts` lines 5-8 and 35-37. Label: read in the code.

The server stores only a hash of the session token. Evidence: `web/backend/server/auth/session.ts` lines 1-3. Label: read in the code.

The session route is `GET /api/analysis/session`. Sign-out is `POST /api/analysis/session/sign-out`. Evidence: `web/backend/server/app.ts` lines 189-190. Label: read in the code.

Each POST under `/api/` needs an allowed Origin. Evidence: `web/backend/server/app.ts` lines 597-599. Label: read in the code.

A native Android client does not send a browser Origin. The current Origin rule will reject a native POST. Label: inferred.

The server has no mobile token route. A search for a mobile or Bearer account token found none. Label: measured.

The Google client secret stays on the server. Evidence: `web/backend/server/auth/config.ts` lines 117-128. Label: read in the code.

### Plans, profiles, and readings

The public plans route returned Free at US$0, Standard at US$18, and Premium at US$99. Evidence: `https://ziwei.yiji.studio/api/analysis/plans` on 2026-12-30. Label: measured.

The code default prices are 1800 cents and 9900 cents. Evidence: `web/backend/server/auth/config.ts` lines 108-109. Label: read in the code.

Free and Standard allow 1 profile. Premium allows 10 profiles. Evidence: `web/backend/accounts/levels.ts` lines 11-16. Label: read in the code.

The profile list route is `GET /api/analysis/profiles`. Evidence: `web/backend/server/app.ts` line 243. Label: read in the code.

A profile list item includes `id`, `name`, `kind`, `updatedAt`, `documentCount`, `tags`, and `locked`. Evidence: `web/contract/api.ts` line 68. Label: read in the code.

Readings include 批命, 批大限, 批流年, and 批流月. Evidence: `web/contract/api.ts` line 7. Label: read in the code.

The website plan table also names monthly notices. Evidence: the public sign-in page. Label: measured.

## Risks

- The Phase 3 ring requirement and the current dial do not agree.
- The offline lint rule blocks account network use.
- The current session cookie and Origin check do not fit a native app.
- CI on `main` fails before tests run.
- This virtual machine cannot take emulator screenshots.
- Server changes need a later authorized change in `yijing.ai`.
- Production, Stripe, and email stay unchanged in this plan.

## Where things are

| Item | Path |
|---|---|
| Manifest | `app/src/main/AndroidManifest.xml` |
| Dial view | `app/src/main/java/com/luopan/compass/ui/LuopanView.kt` |
| Ring labels | `app/src/main/java/com/luopan/compass/luopan/RingLabelProvider.kt` |
| Offline lint | `lint/src/main/java/com/luopan/compass/lint/NoInternetPermissionCheck.kt` |
| Unit test workflow | `.github/workflows/unit-tests.yml` |
| Master compass REQ | `docs/luopan-compass/REQ-luopan-compass.md` |
| Plan for Kane | `docs/plan/luopan-plan.html` |
