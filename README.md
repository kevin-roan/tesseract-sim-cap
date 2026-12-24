# tesseract-sim-cap

Stream an iOS Simulator or Android emulator screen to another device and control it from there.

This is the screen streaming and control code extracted from Tesseract.

## Status

**This is a source extract, not a runnable package.** It has no `package.json` or server, and the TypeScript imports
modules that are not included here (`@tesseract/protocol`, `@tesseract/client`, process, logging and error helpers, and
parts of the desktop app). The TypeScript and its tests will not build as they are.

The exception is the `simcap` Swift helper, which builds and runs on its own on macOS.

## How it works

```
Simulator / Emulator ──frames──▶ host ──H.264 or JPEG──▶ viewer
        ▲                        │  ▲
        └────── touch, keys ─────┘  └──── JSON messages ──┘
```

| | iOS | Android |
| --- | --- | --- |
| Video | `tesseract-simcap` (VideoToolbox H.264), with `idb video-stream` as fallback | `scrcpy-server` over `adb forward` |
| Input | `idb ui` commands | scrcpy control socket |
| Touch | Sent on release as a tap, long press or swipe | Live down, move and up |
| Multi-touch | No | Yes |
| Rotate | Ignored | Yes |

H.264 is passed through to viewers that can decode it (WebCodecs); otherwise `ffmpeg` converts it to JPEG frames.
Viewers of the same device with matching settings share one capture session, and a slow viewer skips frames until the
next key frame.

## Protocol

One WebSocket per viewer.

- Viewer to host (JSON): `touch`, `scroll`, `key`, `text`, `rotate`
- Host to viewer (JSON): `meta`, `size`, `error`
- Host to viewer (binary): one JPEG per message, or a flags byte followed by an Annex B H.264 access unit

The schemas are in [`packages/protocol/src/schemas`](packages/protocol/src/schemas).

## Layout

| Path | Contents |
| --- | --- |
| `apps/controller/native/simcap` | Swift helper that captures the Simulator framebuffer |
| `apps/controller/src/host/ios` | iOS capture sessions, gestures, `simctl` and `idb` |
| `apps/controller/src/host/android` | Emulator management, scrcpy client, capture sessions |
| `apps/controller/src/host/screen-sync.ts` | Frame fan-out and viewer resync |
| `apps/controller/src/ui` | Browser viewer |
| `apps/electron/src/renderer/features/emulator` | Desktop (React) viewer |
| `apps/controller/tests` | Tests |

## Building `tesseract-simcap`

Needs macOS with Xcode. It does not need Screen Recording permission.

```sh
xcrun --sdk macosx swiftc -O -swift-version 5 -target arm64-apple-macos12 \
  -framework VideoToolbox -framework CoreMedia -framework CoreVideo -framework IOSurface \
  -o tesseract-simcap apps/controller/native/simcap/*.swift

./tesseract-simcap probe --udid <UDID>
```

Use `-target x86_64-apple-macos12` on Intel. Options and the output format are in the
[simcap README](apps/controller/native/simcap/README.md).

It uses Apple's **private, undocumented** CoreSimulator and SimulatorKit frameworks, so an Xcode update can break it.
It was verified with Xcode 26.2.

## External tools

Not bundled. Each is under its own license.

| Tool | Used for |
| --- | --- |
| Xcode | iOS Simulator |
| [idb](https://github.com/facebook/idb) and `idb_companion` | iOS input and fallback video |
| Android SDK (`adb`, emulator) | Android devices |
| [scrcpy](https://github.com/Genymobile/scrcpy) | Android video and input |
| [ffmpeg](https://ffmpeg.org) | JPEG conversion |

## Security

Anyone who can reach a screen socket can control the device. If you build a server around this code, require
authentication and do not expose it to untrusted networks.

## License

[MIT](LICENSE)
