# Remi Nusantara — persistent multiplayer package

This package contains both halves of the multiplayer system:

- `client/index.html` — your original game with only its multiplayer module replaced. The original non-multiplayer HTML prefix is byte-for-byte unchanged.
- `cloudflare/` — deployable Cloudflare Worker + SQLite-backed Durable Object room service, including a small mocked server test.
- `original/index.original.html` — untouched copy of the original source.
- `DEPLOY_AND_BUILD.md` — Cloudflare deployment, client configuration, APK rebuild, and physical-device test steps.
- `TEST_REPORT.md` — checks performed and checks still outstanding.

## Implemented multiplayer behaviour

- Replaces public MQTT brokers with a Cloudflare Durable Object WebSocket room service.
- Stable player identities and per-room reclaim tokens.
- 8-second WebSocket heartbeat; foreground timeout detection is approximately 16 seconds.
- Background grace period of up to 60 seconds when the app reports that it is backgrounded.
- Automatic host and client reconnection; returning clients reclaim their previous seat.
- Host-side CPU takeover when a client disconnects.
- Durable full-game snapshot and lobby persistence.
- Automatic host migration when the host disconnects: an active client receives the persisted full state, becomes the new host, and the previous host seat becomes CPU-controlled.
- The previous host can later reconnect and reclaim their saved seat as a client.
- If everyone disconnects, the room snapshot remains stored and dormant. The next returning player can resume it; no game simulation runs while nobody is connected.
- When the target score is reached, the match is marked complete and new joins are blocked. The host can start a new match in the same room.
- Durable Object alarms stop when there are no connected sockets. WebSocket hibernation is used for connected but inactive sessions.

## Important before using it

The Worker must be deployed to your Cloudflare account, and its URL must be configured in `client/index.html`. This package is not already deployed. The source has passed syntax and mocked server tests, but still requires real multi-device testing.

The supplied APK is a compiled Capacitor app, not the Android/Gradle project and signing key. The package therefore does not claim to contain a new installable APK. Follow `APK_BUILD_NOTE.txt` and `DEPLOY_AND_BUILD.md` to rebuild from the original Android project with the same signing key.
