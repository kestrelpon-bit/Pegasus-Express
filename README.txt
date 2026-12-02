PEGASUS EXPRESS CALCULATOR - VERSION 1.6.20

GITHUB REPOSITORY PACKAGE

PACKAGE CONTENTS
- index.html: Pegasus Express Calculator V1.6.20, including native Holdover Time integration
- manifest.webmanifest: Progressive Web App metadata
- service-worker.js: application-shell caching, versioned for V1.6.20
- airports-timezones.json: airport/time-zone lookup data placeholder
- app-icon-192.png
- app-icon-512.png
- apple-touch-icon.png
- icon-512.png
- CHANGELOG.txt
- .gitignore

DEPLOYMENT
1. Download and extract this ZIP.
2. Upload the CONTENTS of the extracted folder to the root of your GitHub Pages repository.
   Do not upload the ZIP itself or create an extra nested folder.
3. Replace the existing repository files when prompted.
4. Commit the changes to the branch/folder configured in GitHub Pages.
5. Open the published site and verify the calculator and PWA installation.

TESTING
The V1.6.20 application was tested in headless Chromium at desktop (1280px) and
mobile (390px) viewport widths. Tests covered Holdover tab rendering, input-card
visibility, calculation result display, countdown behavior, Zulu start-time entry,
timer storage/reset, Quick Reference expansion, and navigation back to BINGO.
All inline JavaScript blocks passed syntax checks.

DATA / ASSET NOTES
This package carries forward the icons and PWA files from the prior V1.6.14
GitHub package. That prior package did not contain the repository's original
assets directory, and its airports-timezones.json was an empty placeholder.
Those items are preserved as-is rather than replaced with invented data.
If your live repository contains additional assets or a populated airport/time-zone
database, retain/restore those originals if the application uses them.

OPERATIONAL NOTE
Holdover Time is provided as a reference calculator. Verify outputs against
current approved FAA guidance and applicable operational publications before use.
