# Build-time checks

Checks run in the preparation environment:

- Original HTML prefix before the multiplayer module is byte-for-byte identical in the updated client.
- Original source backup SHA-256 matches the uploaded original `index(3).html`.
- The uploaded APK's `assets/public/index.html` SHA-256 matches the uploaded original HTML.
- Cloudflare Worker JavaScript passes `node --check`.
- Updated HTML multiplayer script passes `node --check`.
- Mock Durable Object test passes: client sender identity is enforced, host snapshots persist, a connected client is promoted after host loss, and the previous host seat is retained for recovery.

Not yet tested:

- Deployment to the user's Cloudflare account.
- Live WebSocket traffic through Cloudflare.
- Real Android WebView behavior across background/foreground, airplane mode, and process death.
- Full multiplayer gameplay through all round transitions on multiple physical devices.
- A new signed APK. The provided APK is a built artifact, not the Capacitor/Gradle source project or signing key.

Passing syntax and mocked server tests does not replace the live test plan in `DEPLOY_AND_BUILD.md`.
