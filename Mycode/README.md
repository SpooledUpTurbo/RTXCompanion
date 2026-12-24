# RTX Companion

Custom Android companion app for the TVS Apache RTX motorcycle.

Features:
- Turn-by-turn navigation over BLE to the cluster
- Music control (play/pause, next/prev, volume) via media session
- Incoming call alerts and caller ID on the bike display
- Wi-Fi map casting to the bike screen at ≤15 fps (H.264/RTP over UDP)
- Startup image, photo, and video casting modes

## Tech stack

- Kotlin, minSdk 32, targetSdk 35
- Bluetooth LE (GATT), Wi-Fi Direct / NetworkSpecifier
- MediaCodec H.264 encoder, RTP/UDP packetization, TCP control channel
- MapLibre + OSM raster tiles, OSRM/Nominatim routing
- Foreground service, NotificationListenerService, telephony/call state
- Unit tests (JUnit)

## Repo

https://github.com/SpooledUpTurbo/RTXCompanion

## Demo

Commit a video file to the repo (e.g. `assets/demo.mp4`) and link it here:

[Watch demo](assets/demo.mp4)

Or embed it inline:

```markdown
![Demo](assets/demo.mp4)
```

## Build

```
./gradlew :rtxcompanion:assembleDebug
```

## License

MIT
