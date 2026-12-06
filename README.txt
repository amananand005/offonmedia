# offON media PWA

## GitHub Pages upload
Upload these files directly to the **root** of your GitHub repository (no folders):

- `index.html`
- `manifest.json`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

Then open **Settings → Pages** in GitHub and enable deployment from your chosen branch/root if it is not already enabled.

## Notes
- The existing website layout, client portal login flow, and Google Apps Script `SCRIPT_URL` have been preserved.
- The service worker caches the app shell for offline opening.
- External requests are not intercepted or cached, so the Google Apps Script API continues to be requested live.
- Install availability depends on browser support. On Android Chrome, use the visible **Install** button or browser menu. On iPhone/iPad, use Safari → Share → Add to Home Screen.
- After publishing updates to the PWA files, the service worker may take a refresh/reopen cycle to activate the new cache.

Smart install behaviour: the install control is hidden when the PWA is running in standalone mode, and after a successful installation. In browsers without a native install prompt, tapping Install displays the browser-specific Add to Home Screen instructions.
