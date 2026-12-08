# Test design: HACA mobile app (Flutter prototype)

| | |
|---|---|
| **Test item** | HACA (Healthcare Access): a Flutter app prototype for finding and enrolling in health coverage and finding partner hospitals. Android and iOS. |
| **My role** | Built the prototype; now tech lead on the team. Tested here as a QA exercise. |
| **Test basis** | QA reference produced by static review of the code on 7 Dec 2026 (screens, validators, states, platform config, accessibility), plus standard mobile expectations (Android Back behaviour, WCAG 2.x AA, 48 dp touch targets) |
| **Build under test** | `1.0.0+1`, debug APK. The project isn't under version control yet, so the build is identified by the APK's SHA-256, recorded in each run. |
| **Techniques** | Equivalence partitioning, boundary value analysis, state transition testing, error guessing, checklists (accessibility, install) |
| **Author / date** | Haruna Mohammed, 7 December 2026 |

## 1. What this app is, and what that means for testing

The app is a **UI prototype**. It has no backend, no login check, no saved data and no network calls; every list and figure is hard-coded. So this pack tests what a prototype can be judged on:

- **Input validation** on the login, register and enrollment forms
- **Flows and state:** onboarding, enrollment steps, tabs, logout
- **Mobile behaviour:** Back button, rotation, interruptions, offline, install
- **Compatibility** across Android versions and screen sizes
- **Accessibility:** screen reader, text size, contrast, touch targets

Features that are shown but not built (payments, claims, dependents, real hospital data, notifications) are listed as **known limitations** in section 7, not logged as defects. The exception is where the UI makes a promise that matters for safety or trust, for example an emergency **Call 199** button that does nothing. Those are logged.

## 2. Requirements (test basis)

| ID | Requirement |
|---|---|
| HR-01 | Launch: splash for about 3 s, then a 3-page onboarding (Next on pages 1–2, Get Started on page 3, Skip on every page), then Login. |
| HR-02 | Login: email required and must be a valid address; password required. A valid submit shows a 2 s spinner and opens Home. |
| HR-03 | Register: full name, email, phone, password and confirmation required; password at least 6 characters; confirmation must match exactly; Create Account only enabled when the terms box is ticked. |
| HR-04 | Enrollment: 3 steps (provider, plan, personal information) with Previous and Next; the summary shows the chosen provider, plan and annual premium; completing shows a success dialog. |
| HR-05 | Hospitals: case-insensitive search across name, address and specialties; clear button; details sheet with PARTNER badge for partners; Emergency dialog with hotline 199. |
| HR-06 | Navigation: 4 bottom tabs; Logout confirmation returns to Login; the Back button behaves as Android users expect. |
| HR-07 | Platform: Android 7.0 (API 24) to Android 16 (API 36) and iOS 13+; all orientations on Android; survives interruptions; works offline. |
| HR-08 | Accessibility: WCAG 2.x AA contrast (4.5:1 for normal text), every control labelled for screen readers, 48 × 48 dp touch targets, readable at the largest system font size. |

## 3. Compatibility matrix

Only configurations I actually run are recorded as results. Fill in the Result column during the run.

| ID | Device | OS (API) | Screen | Type | Why it's in the matrix | Cases | Result |
|---|---|---|---|---|---|---|---|
| C1 | LG Q60 | Android 9 (API 28) | Record from the device | Physical phone | Real hardware; older Android; mid-range performance | All 18 | |
| C2 | Emulator, Nexus 5 profile | Android 7.0 (API 24) | 360 × 640 dp | Emulator | Lowest supported Android version; narrow screen | Smoke set* | |
| C3 | Emulator, recent Pixel profile | Android 16 (API 36) | Record from the profile | Emulator | Target Android version; gesture navigation | Smoke set* | |
| C4 | Emulator, tablet profile (optional) | Recent API | Record | Emulator | Large screen; landscape | HM-01, HM-05, HM-14 | |
| C5 | iPhone 13 | iOS (record version) | 6.1 in | Physical phone | Supported platform | **Not tested** | iOS builds need macOS and Xcode; no Mac available. Listed so the gap is visible. |

*Smoke set: HM-01, HM-02, HM-05, HM-09, HM-11, HM-14, HM-18.

## 4. Test cases

Full steps are in Qase (`qase-haca-mobile-cases.csv`). Where the code review predicts a failure, the expected result states the **requirement**, and the prediction is noted so the run confirms or disproves it.

| ID | Title | Requirements | Technique | Priority | Expected to expose |
|---|---|---|---|---|---|
| HM-01 | First launch: splash; onboarding; login | HR-01 | State transition | High |  |
| HM-02 | Login: email and password partitions | HR-02 | EP | High | HD-03 HD-04 |
| HM-03 | Register: password length boundary and confirmation | HR-03 | BVA, EP | High |  |
| HM-04 | Register: required fields; phone; terms | HR-03 | EP | High | HD-04 HD-05 |
| HM-05 | Enrollment steps: state transitions | HR-04 | State transition | High |  |
| HM-06 | Enrollment summary shows the selected provider; plan and premium | HR-04 | EP | Medium |  |
| HM-07 | Enrollment with nothing selected | HR-04 | EP | High | HD-01 |
| HM-08 | Switching tabs mid-enrollment | HR-04, HR-06 | Error guessing | Low | HD-08 |
| HM-09 | Hospital search partitions | HR-05 | EP | Medium | HD-09 |
| HM-10 | Hospital details and emergency dialog | HR-05 | EP | High | HD-02 |
| HM-11 | Android Back button behaviour | HR-06 | Error guessing | Medium | HD-06 |
| HM-12 | Logout and relaunch | HR-06 | State transition | Medium |  |
| HM-13 | Interruptions: background; rotate; lock | HR-07 | Error guessing | High | HD-10 |
| HM-14 | Landscape layout | HR-07 | Error guessing | Medium | HD-07 |
| HM-15 | Largest system font size | HR-08 | Error guessing | Medium | HD-07 |
| HM-16 | Screen reader (TalkBack) pass | HR-08 | Checklist | Medium | HD-11 |
| HM-17 | Offline: airplane mode | HR-07 | EP | Low |  |
| HM-18 | Install; launch; uninstall (compatibility smoke) | HR-07 | Checklist | High |  |

**Coverage:** 8 of 8 requirements have at least one case. Boundaries: password length 5/6 (HM-03); enrollment step 0/2 edges (HM-05); time boundaries (splash 3 s, 2 s spinner) are used as interruption points in HM-13.

## 5. Defects found by static review (to confirm on device)

Found by reading the code. **Status stays 'To confirm' until the run reproduces it.** After the run, change each to Confirmed (with evidence) or Not reproduced. Severity = potential impact; priority = urgency for a prototype being prepared for a pilot.

| ID | Defect | Severity | Priority | Confirmed by | Status |
|---|---|---|---|---|---|
| HD-01 | Enrollment completes with no provider, no plan and empty personal details, and the dialog says coverage 'is now active' | High | High | HM-07 | To confirm |
| HD-02 | Emergency **Call 199** only closes the dialog; no call is placed. A safety risk in a healthcare app | Critical | High | HM-10 | To confirm |
| HD-03 | Email check only looks for '@' ('@' alone passes) while the message says 'valid email' | Low | Medium | HM-02 | To confirm |
| HD-04 | Required fields accept spaces only (name, email, phone, passwords) | Low | Medium | HM-02, HM-04 | To confirm |
| HD-05 | Phone number accepts letters and opens the text keyboard | Low | Medium | HM-04 | To confirm |
| HD-06 | Android Back from Register or any Home tab closes the app | Medium | Medium | HM-11 | To confirm |
| HD-07 | Layout overflow predicted in landscape (onboarding) and at the largest font size (Quick Actions, plan card header) | Medium | Medium | HM-14, HM-15 | To confirm |
| HD-08 | Switching tabs throws away enrollment progress and search text | Low | Low | HM-08 | To confirm |
| HD-09 | Hospital search isn't trimmed ('surgery ' finds nothing) and an empty result shows no message | Low | Low | HM-09 | To confirm |
| HD-10 | `setState`/navigation after a delay with no `mounted` check (splash, login, register): possible crash if the screen is gone | Medium | Medium | HM-13 | To confirm |
| HD-11 | Screen reader: icon-only buttons (bell, map, call, directions, edit, password eye, search clear) have no label; selected provider/plan not announced; Sign Up/Sign In links are plain text with about 20 px tap height | Medium | Medium | HM-16 | To confirm |
| HD-12 | Contrast below 4.5:1, e.g. PARTNER badge 2.78:1, Claims value 2.16:1, recent-activity time 1.88:1, white70 subtitles 3.78:1 | Medium | Medium | Accessibility Scanner on C1 | To confirm |
| HD-13 | Hard-coded content contradicts itself: '₦25,000 paid for Family Plan' (priced ₦45,000); coverage 'Active' but expired 31 Dec 2024; 2 active plans vs 1; '150+' hospitals vs 4 | Low | Low | HM-05, HM-06, HM-12 | To confirm |
| HD-14 | No working automated tests: the only test is the unchanged Flutter counter template and always fails; the lint package is misplaced, so lint rules don't run | Medium | High | `flutter test`, `flutter analyze` (already run) | To confirm |
| HD-15 | Release build signed with the debug key; application ID still `com.example.haca_app` | Low | Low (blocker before any store release) | Build config (static) | To confirm |
| HD-16 | App name differs: 'HACA' (Android), 'Haca App' (iOS), 'HACA - Healthcare Access' (in-app title) | Low | Low | HM-18 | To confirm |

HD-14 and HD-15 are already confirmed by running the commands, so mark them Confirmed with the command output as evidence.

## 6. Run plan (about 90 minutes)

1. **Identify the build.** Run `git init` and commit the current code (so future runs can name a commit), then `sha256sum build/app/outputs/flutter-apk/app-debug.apk`. Put the hash in the Qase run's description.
2. **C1, LG Q60:** turn on Developer options and USB debugging, connect, `adb install -r build/app/outputs/flutter-apk/app-debug.apk`. Keep `adb logcat` (or `flutter logs`) running for HM-13. Run all 18 cases. About 60 min.
3. **Accessibility evidence on C1:** install Google's **Accessibility Scanner** from the Play Store and scan Login, Dashboard, Enroll step 2 and Hospitals. Screenshot the results for HD-11 and HD-12.
4. **C3** (and **C2** if the system image is already downloaded): run the smoke set. About 20 min.
5. **After the run:** update section 5 statuses and the matrix Result column, and export the Qase run report.

The debug APK is used on purpose: it shows Flutter's overflow stripes, which makes layout defects visible. Performance in a debug build isn't representative, so no performance results are claimed.

## 7. Known limitations (not built in the prototype; not tested)

Real login, registration, password reset and sessions; enrollment submission; premium payment and payment history; claims; dependents; health records; switch plan; real hospital directory, distances and 'Nearby'; phone calls and directions; notifications; profile editing. The Dashboard 'Get Coverage' and Quick Actions, filter chips, map, bell and profile menu items have no action yet. iOS was not built or run (no Mac).

## 8. Recommendations

1. Fix HD-02 and HD-01 before anyone outside the team sees the app: an emergency button and a coverage confirmation must never mislead.
2. Restore an automated safety net (HD-14): move `flutter_lints` under `dev_dependencies`, replace the template test with widget tests for the login and register validators and the enrollment steps.
3. Put the project under version control and tag every build that is tested.
