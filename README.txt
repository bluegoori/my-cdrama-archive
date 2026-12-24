MY C-DRAMA ARCHIVE — GitHub Pages / PWA package

Files:
- index.html: app
- manifest.webmanifest: installable web-app metadata
- sw.js: offline asset cache
- icon-192.png / icon-512.png: app icons

Publish:
1. Create a public GitHub repository.
2. Upload all files in this folder to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch.
4. Select branch "main" and folder "/ (root)", then Save.
5. Wait for the Pages URL shown by GitHub.

The app stores each visitor's records in that visitor's browser localStorage.
Records are not synchronized between devices or users. Each user should export JSON backups.
