# StayFit — Android fitness MVP

A free, offline-first workout application. No ads, paid features, accounts, network permissions or external services are included. The UI uses local HTML/CSS/JavaScript inside an Android WebView, not a remote website.

## GitHub deployment

Target repository: https://github.com/kunlazonpublishing-hue/stayfit

- Put the contents of this package (including `.github` and `.gitignore`) at the repository root on `main`. Do not overwrite existing files without reviewing them.
- Under Settings > Pages, choose Deploy from a branch, `main`, `/docs`, and save. The expected URL is https://kunlazonpublishing-hue.github.io/stayfit/ after successful deployment. The web copy is `docs/index.html`; keep it in sync with `app/src/main/assets/index.html`.
- Under Actions, enable workflows if prompted, select Android debug APK, and run the workflow on `main`. Download the StayFit-debug-apk artifact after a successful run and extract the APK. This is a debug build for testing, not a signed production release. The workflow has not been run on GitHub yet.
- No open-source license is selected; the owner should choose one explicitly before redistribution of source code under license terms.

## Try the browser version
Open `app/src/main/assets/index.html` in a modern browser. The separately supplied StayFit-v1.1.1-preview.html is identical. Local file storage behavior varies by browser. No internet is needed.

## Build and install on Android
Requirements: Android Studio, JDK 17, Android SDK Platform 35, Android Gradle Plugin 8.7.3 and Gradle 8.9. Gradle dependencies require internet access the first time. No Gradle wrapper binary is bundled.

1. Extract the zip and open the StayFit-Android directory in Android Studio (Open existing project).
2. Select JDK 17 for Gradle and install Android SDK 35 using SDK Manager if prompted. Use a local Gradle 8.9 installation in Gradle settings if Studio requires a Gradle distribution.
3. Sync Gradle. Connect a device with USB debugging enabled or start an emulator (Android 8.0/API 26 or newer; current Android System WebView recommended).
4. Select the app run configuration and Run. Alternatively use Build > Build App Bundle(s) / APK(s) > Build APK(s). With a local Gradle 8.9 installation, `gradle :app:assembleDebug` produces `app/build/outputs/apk/debug/app-debug.apk`.
5. To distribute publicly, test on real devices, choose a unique package ID and brand, prepare store screenshots and privacy information, review current Play policies, and build a signed release AAB through Android Studio. Keep signing credentials private.

## Included
- 17 guided workouts: home strength, dance, walking, cardio, upper/lower strength, core, yoga, mobility, low impact, gym and pelvic floor.
- Four pelvic floor sessions: beginner Kegels (3-second contraction / 6-second release), quick contractions (1 / 5 seconds), endurance (5 / 10 seconds) and relaxation-only breathing. Strengthening is opt-in from the library, not automatically assigned. Includes on-screen safety guidance.
- Beginner, intermediate and advanced filters; equipment and move-by-move instructions.
- Foreground timer, rest phases, pause/resume, skip and end; elapsed time recorded excluding paused time.
- Weekly plan suggestions based on goal days, experience and exercise focus.
- Weekly activity, workout history, optional weight log, local preferences and data deletion.
- No remote storage or tracking. Android backup is disabled.

## Validation and limitations
The original HTML/JavaScript source has been syntax checked and tested in headless Chromium at a mobile viewport (workout filters, timer pause/resume, skip, rest, automatic phase transitions, workout history, weight logging, preferences, weekly plan and data deletion). Browser navigation was blocked by the authoring environment, so the HTML was injected directly and localStorage was replaced with a test shim. Real browser storage persistence and Android device behavior remain unverified. Android SDK/Gradle are absent in the authoring environment and network access is blocked, so no APK/AAB has been compiled or installed. Android compilation, WebView storage, lifecycle, accessibility and various screen sizes need device testing. Timer pauses when the page or native activity becomes hidden; it is not a background timer. A process kill may lose an unfinished session. No video demonstrations, audio coaching, sensors, wearable integrations, automatic calorie estimates, cloud syncing or login are included. Illustrations are static movement-themed icons, not precise form demonstrations. Workout content is a general starting point and should be reviewed by qualified fitness professionals before public release.

Pelvic floor educational references (not a clinical review):
- NIDDK: https://www.niddk.nih.gov/health-information/urologic-diseases/kegel-exercises
- MedlinePlus: https://medlineplus.gov/ency/patientinstructions/000141.htm
- Frimley Health NHS: https://www.fhft.nhs.uk/patients-and-visitors/patient-information-library/pelvic-health-relaxation-exercises/submit/7561

App display name: StayFit. The existing com.motionfit.free Android application ID and motionfit-v1 storage key are retained to preserve compatibility with earlier builds. A standalone HTML copy may have a different browser storage origin. No trademark clearance has been performed. All current features are free; future release terms are up to the owner.
