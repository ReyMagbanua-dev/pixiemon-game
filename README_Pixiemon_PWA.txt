PIXIEMON PWA - INSTALLATION

1. Create a public GitHub repository named pixiemon-game.
2. Upload ALL these files to the repository root: index.html, manifest.webmanifest, sw.js, icon-180.png, icon-192.png, icon-512.png.
3. GitHub repository > Settings > Pages > Source: Deploy from a branch > main > /(root) > Save.
4. Visit https://YOUR-USERNAME.github.io/pixiemon-game/ on iPhone Safari.
5. Share > Add to Home Screen > Open as Web App > Add.
6. Play and close/reopen to check local autosave. Saves are stored on that device and origin only.
7. For older saves, use Hero > Export Save in the old version, then Hero > Import Save in the hosted version.

IMPORTANT: Open through the HTTPS website, not SharePoint preview or Files. Service workers require a secure web origin (HTTPS or localhost).
OFFLINE: After the first successful online load and service-worker installation, the core game should work offline. Google Fonts may fall back to system fonts when offline.
BACKUPS: Export saves regularly. Clearing website data or uninstalling the web app may remove progress. This version has no cloud synchronization.
VISUAL: App icon generated with Microsoft Copilot.
