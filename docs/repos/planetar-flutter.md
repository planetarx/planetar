# planetar-flutter

**The mobile client: operations, channels and a live vessel map on a phone.**

| | |
|---|---|
| Availability | Private repository |
| Part of the system | Applications |
| State recorded | 2026-11-25 |

## What it is

An iOS and Android application in the style of a mobile chat client. It has a rail of operations, a channel list grouped into sections, a conversation view with a composer, and a live map of vessels.

It speaks the same WebSocket protocol as the web workspace, through the same bridge, and subscribes to the same topics. By default it connects to the public feed at planetar.ca.

## State

As recorded on 2026-11-25.

- Built. Verified deployable through TestFlight on 2026-07-13.

## Running it

```sh
flutter pub get
flutter run                                   # the public feed
flutter run --dart-define=BROKER_URL=ws://<host>:<port>
flutter test
```

## Worth knowing

- Flutter and Dart.
- The broker runs only on Linux. For development on macOS the repository includes a small stand-in that speaks the same TCP contract, without the log or shared memory.

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md) · [Roadmap](../../ROADMAP.md)
