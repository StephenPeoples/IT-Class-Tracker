IT CLASS TRACKER — SETUP NOTES

WHAT IS INCLUDED
- index.html: the app
- manifest.webmanifest: Android install information
- sw.js: offline caching
- icon.svg: app icon

IMPORTANT
This is a static Progressive Web App. For the Android "Install app" / "Add to Home screen"
experience and offline caching, it must be served from an HTTPS website. Opening index.html
directly from the ZIP or from a file manager is not the recommended installation method.

SIMPLE HOSTING ROUTE: GITHUB PAGES
1. On a computer, create or sign in to a GitHub account.
2. Create a new repository, for example "it-class-tracker". Choose Private if your GitHub
   plan supports Pages for private repositories; otherwise a public repository is needed
   for free GitHub Pages. The repository contains app code only, not student records.
3. Upload the four files in this folder to the repository's root.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose "Deploy from a branch", select the main branch and
   the /(root) folder, then Save.
6. GitHub will provide an HTTPS Pages address. Open that address in Chrome on your Android.
7. In Chrome, tap the three-dot menu and choose "Install app" or "Add to Home screen".
   The wording varies by Chrome version. Confirm the installation.
8. Open IT Class Tracker from the new home-screen icon. Open it once while online so its
   files can be cached. Then test it in Airplane mode.

DATA AND BACKUPS
- Student names and observations are stored in the browser's local storage on the phone.
- The app does not send student records to GitHub or another server.
- Use "Download full backup" regularly. This creates a JSON file containing classes,
  student lists and all observations.
- Copy that JSON file to a computer and/or encrypted cloud storage you control.
- "Restore a full backup" replaces the app's current data with the selected backup.
- CSV export is useful for opening observation records in Excel, but JSON is the full backup.
- Do not rely on browser storage as your only copy. Clearing Chrome site data, resetting
  the phone, changing browsers or uninstalling/clearing app data can remove local records.

PRIVACY
Use initials or an internal student code if that is more appropriate for your school's
data-protection policy. Protect backup files because they contain student information.
Check your school's rules before storing identifiable student data on a personal device
or third-party cloud account.

LIMITATIONS IN THIS FIRST VERSION
- No automatic cloud sync.
- No login or multi-device sharing.
- The "Save & next student" button moves to the next student; save the current record
  first using "Save observation".
- Deleting a class deletes its student records from the app. Make a backup first.
