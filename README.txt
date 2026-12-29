MYFIT — iPhone workout app

CONTENTS
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline cache

FEATURES
- Workout generation based on selected training focus, time, and equipment checklist
- Track exercise completion, sets, reps, and weight
- Workout history and progress counts
- Gym equipment checklist and local equipment photo gallery
- Rest timer
- Custom app name and color themes
- Local JSON backup/export
- Optional PIN convenience lock

PRIVACY & LIMITATIONS
Workout information and photos are stored in this browser's local storage. They are not sent to a MyFit account or server. This means they do not automatically sync to another device and can be lost if Safari website data is cleared; export backups regularly.
The PIN is a convenience lock, not encryption.
The equipment photo feature saves photos but does not automatically recognize machines. Confirm equipment using the checklist.
The gym lookup is manual in this privacy-first version: enter your gym name and select its equipment. It does not query a gym database.
Workout suggestions are general templates, not medical advice. Choose safe loads and adapt exercises to your ability.

INSTALL ON IPHONE
A PWA must be served from an HTTPS website to install reliably and use the camera. The files in this ZIP are ready to host as a static site at no cost using GitHub Pages:
1. Create a GitHub account if you do not already have one.
2. Create a new public repository (for example, myfit-app).
3. Upload index.html, manifest.webmanifest, and sw.js to the repository root.
4. In repository Settings → Pages, choose deploy from branch, select main and /(root), then Save.
5. Open the published HTTPS address in Safari on your iPhone.
6. Tap Share → Add to Home Screen → Add.
7. Open MyFit from your Home Screen. Your app data stays in Safari's local site storage on that iPhone.

The app source is hosted publicly if using a public GitHub Pages repository, but your workout data/photos remain local to the phone. Do not put private information into the source files.
