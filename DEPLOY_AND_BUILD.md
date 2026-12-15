# Deploy and rebuild

## 1. Deploy the room server

1. Install Node.js (current LTS). The project installs Wrangler locally through `npm install`.
2. Open a terminal in the `cloudflare` folder.
3. Run `npm install`.
4. Run `npx wrangler login` and authorize your Cloudflare account.
5. Run `npm run deploy`.
6. Copy the deployed `https://....workers.dev` address. Use `wss://....workers.dev` in the game client.
7. Open `https://....workers.dev/health`; it should return `{"ok":true,...}`.

The first deployment creates the SQLite-backed Durable Object namespace through the migration in `wrangler.toml`. Keep the same Worker name and namespace for future deployments; changing them creates a different room database.

## 2. Configure the game client

In `client/index.html`, find:

`const MP_SERVER_URL = 'wss://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev';`

Replace the placeholder with your actual Worker URL. Do not include `/room/...`; the client adds that path itself.

## 3. Build the APK

Copy the configured `client/index.html` into your Capacitor project's `www/index.html` (or the web asset directory configured by your Capacitor project), then run your normal Android build process, for example:

`npx cap sync android`

Open the Android project in Android Studio and build a signed APK/AAB. Keep your original HTML and APK backups.

## 4. Multiplayer test plan

Test with two independent devices or one device plus a browser:

1. Host creates a room; client joins; verify lobby and game start.
2. Client toggles airplane mode for 15 seconds, restores internet, and verifies the same seat is restored.
3. Close the client app; verify host reports disconnect and the seat becomes CPU-controlled; reopen and rejoin.
4. Close the host app while a client is connected; verify host migration, restored game state, and CPU takeover of the old host seat.
5. Close all clients and host; reopen a client and verify the room can be resumed from its saved snapshot.
6. Repeat during draw, meld, discard, dice, round transition, and scoring.

When the target score is reached and the match is complete, new joins are blocked; the host can start a fresh game in the same room. Do not distribute the APK until these tests pass on real devices. This source package has not been deployed into your Cloudflare account or exercised against your Android build environment.

## Known boundary

A room with no connected players is stored and dormant, but no CPU match simulation runs while nobody is connected. On the next join, the last persisted game snapshot is restored. The game simulation itself runs in the elected host's game client; the Durable Object is the persistent room coordinator and snapshot store, not a full port of every Remi rule into server-side code.
