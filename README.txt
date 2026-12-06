MALLIGAI & MAHOGANY WEDDING TELEPHONE — TEST BUILD 0.2

This is an offline-capable Android PWA prototype. It is not yet a signed APK.

WHAT'S INCLUDED
- Malligai/jasmine ivory, mahogany, banana-leaf green and brass-gold visual theme
- Gentle jasmine/petal motion on welcome and thank-you screens
- Subtle lamp glow on recording preparation
- Pulsing recording indicator and 3-minute app timer
- Guest name, front-camera video and microphone capture
- Local IndexedDB storage and host download list

NEXT STEPS USING YOUR SAMSUNG S24 (NO LAPTOP)
1. Download and extract this ZIP on the S24 (My Files > Downloads > ZIP > Extract).
2. These files must be hosted on an HTTPS address for browser camera/microphone permissions. Opening index.html directly from My Files will NOT work.
3. Create a GitHub account if you don't already have one. In Chrome, open github.com, create a new public repository (for example, wedding-telephone), and upload index.html, manifest.webmanifest and sw.js from the extracted folder.
4. In the repository, open Settings > Pages. Set deployment source to Deploy from a branch, choose main and /(root), then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS Pages address on the S24 in Chrome.
6. Use Chrome menu > Install app / Add to Home screen. Open the installed app once while online so it caches its shell.
7. Test in this order: (a) grant camera/mic permission, (b) make a 10-second test clip, (c) check video and sound, (d) verify sound comes from the handset mic, (e) download and play the clip, (f) turn on airplane mode and repeat.
8. Once tested, open the same HTTPS address on the Realme Narzo N61, install it there, grant permissions and repeat all tests.

IMPORTANT TECHNICAL NOTES
- Camera/microphone require HTTPS and user permission.
- Android Chrome decides which microphone is active. Plug the handset in before granting permission; test with the actual handset and adapter. If the headset mic is not selected, we will need a compatible TRRS/USB-C audio solution and/or native Android implementation.
- The app stores video blobs in browser IndexedDB on that device. Do not clear site data, browser data, or uninstall before exporting.
- The browser's supported MediaRecorder format varies; this build chooses MP4 if supported, otherwise WebM. Test playback on the target phone.
- The 3-minute cutoff is app-enforced. Test it on the final target phone and keep the app in the foreground.
- This prototype does not yet provide encrypted storage, password-protected admin, automatic cloud backup, sensor-based handset pickup, or native kiosk lock.
- Keep a separate backup of every exported clip. Check available storage before the event.
