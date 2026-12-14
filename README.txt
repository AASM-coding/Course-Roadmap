MEE-Roadmap PWA package

Upload the CONTENTS of this folder to the same website root, keeping this structure:
- index.html
- manifest.webmanifest
- service-worker.js
- icons/

The site must be served over HTTPS (or localhost for testing). Keep the app files on the same origin and in the same folder/root so the service worker scope works.

Android: open the HTTPS website in Chrome, then choose Install app / Add to Home screen.
iPhone: open the HTTPS website in Safari, tap Share, then Add to Home Screen. Open it from the new home-screen icon for the standalone app experience.

The service worker caches only the app shell and icons. Supabase/account data and third-party scripts are intentionally not cached. Full data sync still depends on the Supabase account/cloud configuration.
