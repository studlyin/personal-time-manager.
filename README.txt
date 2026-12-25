PERSONAL TIME MANAGER – Notification fix 1.0.2

Upload/replace these three files in the ROOT of the existing GitHub repository:
- index.html
- manifest.webmanifest
- sw.js

Then wait for GitHub Pages deployment. On Samsung:
1. Open https://studylyin.github.io/personal-time-manager/ in Chrome or Samsung Internet.
2. Reload the page. If previously installed as PWA, close it fully and reopen; if old code persists, clear this site's cache/data or remove and reinstall the PWA.
3. Tap "Cho phép thông báo" and accept the Android/browser permission prompt.
4. Tap "Thử thông báo" while the page is open.
5. If still absent, Android Settings > Apps > Chrome (or Samsung Internet) > Notifications: allow notifications; also check Do Not Disturb and notification categories.

Technical change: use ServiceWorkerRegistration.showNotification() rather than new Notification(), which is the appropriate route for Android browsers.

Important limitation: scheduled reminders are still checked by JavaScript while the page/PWA is running. This does not provide guaranteed exact-time alarms after Android suspends or kills the app. No paid service or account is used.
