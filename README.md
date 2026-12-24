# RTX Companion

A custom Android companion app built in **Kotlin** for the **TVS Apache RTX** motorcycle. It pairs turn-by-turn navigation, music control, call alerts, and real-time TFT screen casting in a lightweight, rider-focused experience.

> Built for pure riding — low-latency communication, isolated dual-network routing, and minimal dependencies.

---

## Demo

<!-- Drag and drop your local demo video (.mp4 / .mov) below in GitHub's editor, then remove this comment. -->

*Demo video coming soon — drop local clip here.*

---

## Features

- **Turn-by-Turn Navigation** — Search destinations with debounced autocomplete, compute live routes, track rider progress, reroute automatically off-course, and push live maneuver guidance to the instrument cluster over Bluetooth.
- **TFT Map Casting** — Stream a custom-rendered map straight to the bike's display over a private local Wi-Fi link, capped smoothly for the cluster hardware.
- **Media & Photo/Video Casting** — Cast a one-shot startup image on navigation launch, display photos, or loop videos smoothly with automatic frame pacing.
- **Music Control & Metadata** — Display active track info (title, artist, album, playback state, progress, volume) across media apps and browser tabs, and handle handlebar/cluster playback controls.
- **Call Alerts & Actions** — Resolve caller identity, push live call status and ringing alerts over Bluetooth, and trigger accept, reject, mute, and quick-reply actions from the cluster.
- **Phone Status Sync** — Keep the cluster updated with signal, battery, clock, date, and missed-call state.
- **Built-in Diagnostics** — Per-session file logging with crash capture, live casting metrics, and one-tap log sharing via Android's share sheet.

---

## How It Works

### Architecture
- **Foreground Service Engine** — Coordinates Bluetooth, Wi-Fi, GPS, media, calls, and casting in one lifecycle-safe background service with automatic reconnection and retry backoff.
- **Bluetooth Low Energy Link** — Handles discovery, pairing, session management, and bidirectional exchange of navigation, media, call, and telemetry state over BLE.
- **Dual-Network Isolation** — Explicitly pins bike-to-phone streaming sockets to the motorcycle's local Wi-Fi link while routing maps, search, and geocoding strictly over the phone's internet connection. Both stay active simultaneously without interfering.
- **Offscreen Map & Routing Pipeline** — Uses a custom raster-tile renderer with memory and disk caching alongside open geocoding and routing services — no heavy map SDK bloat.
- **Hardware-Accelerated Video Pipeline** — Renders frames offscreen, encodes them to H.264 using `MediaCodec`, and streams them in real time over the local Wi-Fi link alongside a lightweight control channel.
- **Smooth Media Decoding** — Decodes video sequentially with `MediaExtractor` and `MediaCodec` on a dedicated worker thread, pacing frames by presentation timestamps and retaining the latest frame to prevent UI or stream stalls.
- **Media & Call Integration** — Combines `MediaSessionManager` with a `NotificationListenerService` fallback for broad app compatibility (including browser-based players), and bridges telephony state with Android's telecom and audio APIs.
- **Custom Dark UI** — Programmatic Material UI styled with a high-contrast instrument-cluster aesthetic, separated into focused Home, Navigation, and Media Cast screens.

---

## Tech Stack

| Area | Tools |
| --- | --- |
| Language & Platform | Kotlin, Android SDK 32–35 |
| Connectivity | Android BLE (GATT), `WifiNetworkSpecifier`, explicit `Network` socket binding |
| Video & Media | `MediaCodec`, `MediaExtractor`, `MediaSessionManager`, `NotificationListenerService` |
| Maps & Routing | Custom raster tile renderer (memory + disk cache), OpenStreetMap tiles, Nominatim, OSRM |
| UI & Core | AndroidX, Material Components, `TelecomManager`, `AudioManager`, `FileProvider` |
| Testing | JUnit unit tests covering core logic, routing math, and framing |

---

## Engineering Highlights

- **Zero heavy map SDKs** — Built rendering, caching, progress tracking, and off-route detection directly on Android APIs.
- **Resilient networking** — Separated local cluster traffic from internet traffic so no-internet bike Wi-Fi never blocks routing or search.
- **Steady frame delivery** — Fixed-delay scheduling, dedicated decode threads, and periodic encoder refreshes prevent bursty stutter and visual drift.
- **Background-ready design** — Offscreen rendering avoids screen-capture APIs, allowing navigation and casting to run cleanly in a foreground service.
- **Testability & observability** — Modular pure-Kotlin components backed by unit tests and shareable session logs for rapid field debugging.

---

## Note on Source Availability

This repository intentionally contains only this overview (`README.md`) to avoid exposing device-specific communication details.
