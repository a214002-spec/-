# NoteNest — Project 2

**Student:** XU LUYU (A214002)  
**Programme:** Computer Science (Software Technology), Universiti Kebangsaan Malaysia  
**Instructor:** NORIZAL (verify the official spelling)  
**Course:** TM2213 Mobile Programming / Mobile Application Programming  
**SDG:** 4 — Quality Education

## Problem and purpose

Students may struggle to organize study notes, deadlines, revision and focus time. NoteNest keeps their personal study materials in one place, helps them find public reading resources, supports active recall through motion input, and enables voluntary sharing of learning tips. It extends the original NoteNest Project 1 V2 and the Login/Room Lab 5; the green design and original study tools remain.

## Screens (13 distinct screens including login)

| Screen | Function |
|---|---|
| Login | Offline classroom login with matric/password validation and remember ID |
| Home | Progress overview, original tools and connected learning tools |
| Add Note | Create a note with category and priority |
| My Notes | Search/filter notes |
| Note Details | Read, edit, delete a note |
| Study Planner | Create, complete and delete tasks |
| Focus Timer | 25-minute timer, pause/reset |
| Flashcards | Create, reveal and delete revision cards |
| Study Summary | Notes, tasks and focus statistics |
| Profile | Student profile, daily focus target and sign out |
| Book Finder (new) | Search live Open Library data and save a reference to Room |
| Shake Review (new) | Read accelerometer data and reveal/hide flashcard answers |
| Study Community (new) | Publish/refresh/delete study tips via Firestore; save tips to Room |

## Run on Android Studio

1. Extract the ZIP. Open the outer project folder containing `settings.gradle.kts` (not the app subfolder).
2. In Android Studio settings, select **Gradle JDK 17** (JDK 21 also works with Gradle 8.9). Install SDK Platform 35 and Build-Tools 35.0.0 in SDK Manager.
3. Sync Gradle, select the app run configuration and an API 24+ emulator or Android phone. API 26+ is useful for Database Inspector. Connect to the internet for the first Gradle sync.
4. Click Run. Login using **A214002 / 123456** or the Fill demo account button. This is a single-user offline demonstration login, not real password security. Never use personal passwords.
5. The local app and API/sensor screens can start without Firebase configuration. To demonstrate the cloud criterion, complete the next section and test actual server writes.

Build stack: AGP 8.7.3, Gradle 8.9 wrapper, Kotlin 2.0.21, Java 17, Compose BOM 2024.12.01, Room 2.7.0, Retrofit 2.11.0, Firebase BOM 33.7.0. The included wrapper JAR and both scripts are copied from Lab 5.

**Package/application ID:** `com.example.a214002_xu_luyu_norizal_project2`  
New application ID and database name allow Lab 5 and Project 2 to coexist. Previous functions and data schema are preserved, but previous installed records are not automatically migrated. New Project 2 data is saved persistently.

## Required Firebase setup

Use your own Firebase project. The app includes code and rules, but no fake or shared Firebase credentials.

1. Open <https://console.firebase.google.com/> → Create a project (e.g. NoteNest-A214002). Analytics is optional.
2. Register an Android app with package **com.example.a214002_xu_luyu_norizal_project2**. SHA-1 is not required for the anonymous authentication used here.
3. Download `google-services.json` and put it directly inside this project's `app/` folder, alongside `build.gradle.kts`. Do not rename the file. The Gradle build applies the Google Services plugin when this file exists.
4. Open Authentication → Get started → Sign-in method → enable **Anonymous** and save.
5. Open Firestore Database → Create database → select a supported location → start in production mode.
6. Open Firestore Rules. Copy the whole file `firestore.rules` from the project's root, replace the console rules, then Publish. Never use public allow-all rules.
7. Sync Gradle and run the app again. Login. Home → Study Community → Refresh from server. Enter a non-private example tip, check the sharing notice and Publish tip. The UI confirms only after Firestore acknowledges the write. In Firestore Data, verify collection `study_tips` and the new document.
8. Close/reopen the screen and refresh; or run another installation linked to the same Firebase project to see shared tips. Only the writing device's anonymous UID can delete its own documents. An anonymous identity is tied to that installation; clearing app data or uninstalling may lose access to previous posts.

The local student login is deliberately separate from anonymous Firebase authentication. Anonymous auth gives Firestore a UID for rules. The app does not upload private Room notes, tasks, flashcards, matric number or passwords. The community is a small academic demo; posts are visible to authenticated app users, so do not share private/sensitive material. No production moderation, abuse protection or account recovery is included.

If "Cloud setup required" appears, verify the JSON path and rebuild with Gradle Sync. If PERMISSION_DENIED appears, verify the published rules and Anonymous sign-in. If sign-in is disabled or the network fails, the screen shows an error without stopping Room. A timed-out queued write can still reach Firestore later: refresh before retrying.

## REST API

`BookApi.kt` calls Open Library:
`GET https://openlibrary.org/search.json?q=computer%20science&fields=key,title,author_name,first_publish_year&limit=12`

Retrofit deserializes JSON into BookResponse/Book; the StudyToolsViewModel tracks loading, success, empty response and errors. No API key is needed. Search is triggered only by the button, and returned author/title/year are real data. Save reference to My Notes inserts a private Room note. Links in the note identify Open Library works; book text is not downloaded.

## Hardware sensor

`MotionSensor.kt` registers a real Android TYPE_ACCELEROMETER using SensorManager. The live X/Y/Z values and magnitude are in m/s². The magnitude is sqrt(x²+y²+z²). Values exceeding 16 m/s² with a reset below 12 m/s² and a one-second cooldown trigger an answer toggle. Sensor registration is active only on the Shake Review screen while the host is resumed; it is unregistered when paused or the composable is disposed. The screen provides a manual answer toggle if the device lacks a sensor. Demo on a phone or use emulator Extended Controls → Virtual sensors → Device Pose/acceleration if supported by the installed emulator. Hold the device securely and gently move it; the UI displays the detected count.

## Room and ViewModel

`MainActivity / AdvancedScreens → NoteViewModel → NoteRepository → NoteDao → NoteDatabase`. Notes, tasks, flashcards and the demo user record are stored in `notenest_project2.db`. Room returns reactive Flow lists; the ViewModel observes them and Compose updates automatically. Goals and daily focus seconds use SharedPreferences. The focus timer runs while the foreground app is active and pauses when the app leaves the foreground; it does not run as a background service.

`StudyToolsViewModel` owns API results, network state and Firestore UI state. Firestore reads explicitly use Source.SERVER; publishing and deleting wait for server confirmation. Local persistence remains independent of network status.

## Evidence / testing before submission

- Read START_HERE_CN.md for exact operation steps and DEMO_QA.md for the VSR and question practice.
- Run the manual cases in TEST_CHECKLIST.md and take actual screenshots.
- Open View → Tool Windows → App Inspection → Database Inspector, pick NoteNest's process and show notes and flashcards data after creating them.
- In Firebase console, open Firestore Data and show the published study tip.
- Upload seven lab/project videos to YouTube as Unlisted. Populate the e-Portfolio configuration at docs/portfolio-data.js and screenshots under docs/evidence/.
- Upload the complete project (exclude local.properties, build outputs and your google-services.json) to GitHub. Repository and e-Portfolio title: **A214002_XU_LUYU_NORIZAL_Project2**.
- Enable GitHub Pages in repository Settings → Pages → Deploy from a branch → main → /docs. Open the Pages URL and verify all links. In UKMFolio, select Project 2, SDG 4, NoteNest, and use the **e-Portfolio URL** in the VSR Link field.
- The assignment states Dec 27, 2026 at 11:59 PM and 1 mark/day late; confirm late submission with the instructor.

## Verification status

All 10 Kotlin source files passed a tree-sitter syntax parse (not a Kotlin compiler build). All Android XML resources parsed successfully, and the portfolio JavaScript passed a Node syntax check. Archive structure and wrapper JAR identity are checked. The Open Library endpoint was separately requested with the exact fields/limit and returned 12 real search results. The Gradle wrapper was invoked, but the distribution download failed in this workspace, and Android SDK/emulator are absent. APK compilation, on-device behavior and Firebase sync are not verified here. Add your real Firebase configuration, build and execute the manual checklist before presenting. The portfolio is a template awaiting your actual screenshots, video links and repo URL.

## References

- Android Jetpack Compose: <https://developer.android.com/develop/ui/compose>
- Android Room: <https://developer.android.com/training/data-storage/room>
- Android Motion sensors: <https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion>
- Retrofit: <https://square.github.io/retrofit/>
- Open Library Search API: <https://openlibrary.org/dev/docs/api/search>
- Firebase Android setup: <https://firebase.google.com/docs/android/setup>
- Firebase Anonymous Auth: <https://firebase.google.com/docs/auth/android/anonymous-auth>
- Firestore rules: <https://firebase.google.com/docs/firestore/security/get-started>
- GitHub Pages: <https://docs.github.com/en/pages>
- AI assistance: ChatGPT helped extend existing source code, plan UI and prepare explanations. The student should run, review, understand and verify the final project.
