# Roadmap

## Vision

`gpucontext` is the shared foundation for the [gogpu](https://github.com/gogpu) ecosystem, providing interfaces and utilities for GPU resource sharing without circular dependencies.

## Current: v0.32.3

- `KeyEvent.LayoutText` on key presses; breaking pre-v1.0: `EventSource.OnKeyPress`/`OnKeyRelease` take `KeyEvent`
- IME contract (ADR-045): one `IMEController` (cursor area, content type, surrounding text, cancel,
  capabilities), `IMEState` with UTF-8 byte ranges, optional `IMEEventSource`
- `TextureRegionUpdater.UpdateRegion` struct API (`image.Rectangle` + `ImageDataLayout`, #484)
- `DeviceProvider.DownlevelCapabilities()` (ADR-071)
- `DeviceProvider.Features()` — query device capabilities (FeatureRayQuery, etc.)
- SurfaceCompositor interface (ADR-067)
- MouseButton/Modifiers stringers
- Key enum redesign (grouped explicit bases, binary-stable)
- DamageSource registration (ADR-065)
- SubpixelLayout on PlatformProvider (ADR-024)
- AdapterInfo on DeviceProvider (ADR-020)
- WindowChrome.SetFullscreen / IsFullscreen (ADR-018)
- CursorMode (Locked/Confined/Normal) for mouse grab
- WindowProvider, PlatformProvider, DeviceProvider, TextureUpdater, EventSource

## Released

### v0.32.3 (2026-12-15)
- `KeyEvent.LayoutText` — layout text of a key press (Shift applied; Option/Meta/Alt/Ctrl/Command ignored; control
  text preserved), with `EventSource.OnKeyPress`/`OnKeyRelease` now taking `KeyEvent` (breaking, pre-v1.0)
- deps: gputypes v0.9.2 → v0.9.3

### v0.32.2 (2026-12-14)
- Go floor raised (the minimum is in the README and `go.mod`); CI reads it from `go.mod` with `GOTOOLCHAIN=local`

### v0.32.1 (2026-11-25)
- deps: gputypes v0.8.2 → v0.9.2

### v0.32.0 (2026-11-08)
- IME contract per ADR-045 (breaking: `SetIMEPosition` → `SetIMECursorArea`, `IMEState` cursor fields → ranges),
  based on gpucontext#30 by @besmpl
- docs: `WindowProvider.RequestRedraw` is safe from any goroutine

### v0.31.3 (2026-08-31)
- deps: gputypes v0.8.0 (ADR-072 struct params)

### v0.31.2 (2026-08-30)
- docs: fix README and ROADMAP for struct-based UpdateRegion API

### v0.31.1 (2026-08-30)
- `TextureRegionUpdater.UpdateRegion` — struct API: `image.Rectangle` + `ImageDataLayout` (#484)

### v0.31.0 (2026-08-30)
- `TextureRegionUpdater.UpdateRegion` — `bytesPerRow` parameter (pre-v1.0, #484)

### v0.30.0 (2026-08-30)
- `DeviceProvider.DownlevelCapabilities()` (ADR-071)

### v0.29.0 (2026-08-27)
- `DeviceProvider.Features()` — gputypes.Features bitfield for capability queries

### v0.28.0 (2026-08-13)
- MouseButton.String(), Modifiers.String()

### v0.27.0 (2026-08-10)
- SurfaceCompositor interface (ADR-067)

### v0.26.0 (2026-08-10)
- Key enum redesign (grouped explicit bases)

### v0.24.0 (2026-07-21)
- DamageSource registration (ADR-065)

### v0.18.0 (2026-05-09)
- SubpixelLayout on PlatformProvider

### v0.12.0 (2026-04-09)
- CursorMode + PointerEvent DeltaX/DeltaY for mouse grab (gogpu#173)

### v0.11.0 (2026-03-20)
- WindowChrome interface for frameless window support

### v0.10.0 (2026-03-11)
- Typed Device/Queue interfaces, removed HalProvider

### v0.9.0 (2026-02-27)
- WindowProvider DPI/HiDPI support

### v0.8.0 (2026-02-15)
- WindowProvider, PlatformProvider, CursorShape, NullProviders

### v0.7.0 (2026-02-05)
- TextureUpdater interface for dynamic texture content

### v0.6.0 (2026-01-31)
- Gesture events (GestureEvent, GestureEventSource)

### v0.5.0 (2026-01-31)
- W3C Pointer Events Level 3, scroll events, CI/CD

### v0.4.0 (2026-01-30)
- Texture interfaces, touch input support

### v0.3.1 (2026-01-29)
- Update gputypes to v0.2.0

### v0.3.0 (2026-01-29)
- Import gputypes for unified WebGPU types

### v0.2.0 (2026-01-27)
- IME support for CJK input

### v0.1.1 (2026-01-27)
- Initial release with DeviceProvider, EventSource, Registry

## Future Considerations

### v1.0.0 — API Freeze
- Stable API guarantee
- Full WebGPU spec coverage
- Comprehensive documentation

## Non-Goals

- This package will **never** contain implementations
- This package will **never** have external dependencies (beyond gputypes)
- This package focuses on **interfaces**, not concrete types
