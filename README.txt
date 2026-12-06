VERSION 0.8 — CLEAN TEXT + AUTO VIDEO DOWNLOAD

Changes:
- Removes the obstructing green flower / icon rows from the ready and thank-you screens.
- Keeps the large mandap photograph as the primary decoration.
- Retains the existing local IndexedDB database name and schema: MalligaiMahoganyGuestbook.
- After each recording is saved to IndexedDB, automatically starts a download of a separate video file.
- Updates the service worker cache to v08 and precaches mandap-ceremony.png.

Upload/replace all four files in the GitHub Pages repository:
1. index.html
2. manifest.webmanifest
3. sw.js
4. mandap-ceremony.png

After commit/deployment, open the GitHub Pages URL with ?v=08 at the end.
Confirm the bottom-right host button says V0.8.

VIDEO STORAGE IMPORTANT:
This web/PWA version keeps a local IndexedDB copy and starts a browser download into the phone's Downloads folder. Android/Chrome may show a download permission or confirmation. It cannot silently write directly to the Gallery/Movies folder. A native Android app using Android MediaStore is required for reliable direct Gallery saving.

KIOSK MODE:
This GitHub Pages version is an installable web app/PWA, not yet a native APK. For the event, Android screen pinning can keep the app on screen, but true managed kiosk/lock-task mode requires a native Android app and device-owner provisioning or an appropriate kiosk-management setup. Do not assume that a PWA alone can prevent all system navigation.

DATA SAFETY:
Do not clear Chrome site data or uninstall the PWA until all existing test videos have been exported and checked. The database name is intentionally unchanged to preserve existing IndexedDB recordings.
