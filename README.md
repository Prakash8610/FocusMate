# FocusMate

A mobile-first student productivity PWA based on your uploaded StudyMate Offline HTML project and the FocusMate reference screenshot.

## What is included
- Tasks, deadlines and priorities
- Notes and note exports
- Exam timetable and countdown
- Pomodoro/focus timer and study-session tracking
- Flashcards, quizzes, syllabus tracker
- Analytics, achievements, backup/import
- Local IndexedDB storage
- Installable PWA shell and offline cache

## Run it on your computer
1. Install Visual Studio Code.
2. Extract this ZIP into a folder named `FocusMate`.
3. In VS Code choose **File → Open Folder** and select `FocusMate`.
4. Install the VS Code extension **Live Server**.
5. Right-click `index.html` → **Open with Live Server**.
6. Open the local URL in Chrome or Edge.

Do not open the HTML by double-clicking it when testing PWA/offline installation. A local web server is needed for service workers.

## Put it on GitHub
1. Create/sign in to GitHub.
2. Create a public repository named `focusmate`.
3. Upload the files in this folder to the repository root (not the ZIP itself).
4. Open **Settings → Pages**.
5. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
6. Wait for the Pages deployment and open the published URL.

## Install on Android
Open the deployed HTTPS URL in Chrome → menu ⋮ → **Install app** or **Add to Home screen**.

## Important limitations in this first version
- Your study records are stored in the browser on the current device. They are not synced across devices.
- Clearing browser/site data can erase local records. Use Settings → Export backup regularly.
- The app has no cloud database or login yet.
- The optional Gemini feature in the inherited code sends prompts to Google's service. A key entered in this front-end is visible to anyone who can inspect the browser and should not be treated as a secure production secret. We will move AI calls behind a backend before public launch.
- Browser notifications are limited; the timer works while the app is running, but reliable background alarms need a native Android implementation or a push-notification backend.
- This is a PWA (installable web app), not yet a Play Store APK.

## Next development stages
1. Verify the UI and features.
2. Add cloud authentication and database (e.g. Supabase).
3. Add secure AI backend integration.
4. Add reliable reminders and package for Android if required.
