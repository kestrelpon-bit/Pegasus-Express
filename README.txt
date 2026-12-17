PEGASUS EXPRESS CALCULATOR
GitHub Pages deployment package

CONTENTS
- index.html              Main Pegasus Express Calculator application.
- manifest.webmanifest    Progressive Web App metadata.
- service-worker.js        Application shell caching and update support.
- app-icon-192.png        Browser/PWA icon (192 x 192).
- app-icon-512.png        High-resolution PWA icon (512 x 512).
- apple-touch-icon.png    iOS home-screen icon (180 x 180).

DEPLOY WITH GITHUB PAGES
1. Create a GitHub repository.
2. Upload every file in this folder, preserving the filenames and folder structure.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select the main branch and the / (root) folder, then Save.
6. Wait for GitHub Pages to publish the site. Open the published URL.

IMPORTANT
- Keep index.html, manifest.webmanifest, service-worker.js, and the icon files together in the repository root.
- The service worker and install/update features require HTTPS. GitHub Pages provides HTTPS.
- The calculator can be opened directly as a web page; installation as a PWA is optional.
- Airport timezone lookup uses the application's built-in/cache mechanisms and its online airport lookup fallback. The optional airports-timezones.json companion database is not included.

SOURCE VERSION NOTE
The uploaded source filename was -------Pegasus_Express_Calculator_V1.6.68(1).html. The HTML's embedded document title identifies the application as V1.6.65, and its application-version metadata identifies 1.6.54. This package preserves the uploaded HTML unchanged rather than silently changing its internal version labels.
