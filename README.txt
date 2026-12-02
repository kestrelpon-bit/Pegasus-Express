PEGASUS EXPRESS CALCULATOR — VERSION 1.6.14

GITHUB REPOSITORY PACKAGE

CONTENTS
- index.html: Pegasus Express Calculator application
- manifest.webmanifest: Progressive Web App metadata
- service-worker.js: application shell caching
- airports-timezones.json: airport/time-zone lookup data placeholder
- app-icon-192.png, app-icon-512.png, icon-512.png, apple-touch-icon.png: app icons
- CHANGELOG.txt: release notes

DEPLOYMENT
1. Extract this ZIP.
2. Replace the contents of the GitHub repository with the contents of this folder.
3. Commit the files to the repository's publishing branch.
4. In GitHub, open Settings > Pages and confirm the publishing source and branch.
5. Open the published site and test the calculator, PWA installation, and offline behavior.

IMPORTANT DATA NOTE
The original repository's airports-timezones.json contents and assets folder contents were not present in the files available for this package build. The included airports-timezones.json is an empty placeholder so the application request resolves without a 404; airport-specific lookup data will need to be restored if that feature depends on the database. The assets directory from the screenshot was not available to copy.

This package is based on Pegasus_Express_Calculator_V1.6.14.html.
