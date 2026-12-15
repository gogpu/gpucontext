# gpucontext

Shared GPU infrastructure for the [gogpu](https://github.com/gogpu) ecosystem.

**Requirements:** Go 1.27 or newer

## Overview

`gpucontext` provides interfaces and utilities for sharing GPU resources across multiple packages without circular dependencies.

## Relationship to gputypes

| Package | Purpose | Dependencies |
|---------|---------|--------------|
| [gputypes](https://github.com/gogpu/gputypes) | WebGPU types (enums, structs, constants) | **ZERO** |
| **gpucontext** | Interfaces (DeviceProvider, EventSource, WindowChrome, Texture) | imports gputypes |

gpucontext imports gputypes to use shared types in interface signatures, ensuring type compatibility across the ecosystem.

## Installation

```bash
go get github.com/gogpu/gpucontext
```

## Features

- **DeviceProvider** — Interface for injecting GPU device, queue, and feature queries (typed, zero `any`)
- **WindowProvider** — Window geometry, DPI scale factor, and redraw requests
- **PlatformProvider** — Clipboard, cursor, dark mode, and accessibility preferences
- **CursorShape** — 12 standard cursor shapes (arrow, pointer, text, resize, etc.)
- **EventSource** — Interface for input events (keyboard, mouse, window, IME)
- **PointerEventSource** — W3C Pointer Events Level 3 (unified mouse/touch/pen)
- **ScrollEventSource** — Scroll/wheel events with pixel/line/page modes
- **Texture** — Minimal interface for GPU textures with TextureUpdater/TextureRegionUpdater/TextureDrawer/TextureCreator
- **IME Support** — Input Method Editor for CJK languages (Chinese, Japanese, Korean)
- **WindowChrome** — Custom window chrome for frameless windows (hit testing, minimize/maximize/close) + runtime fullscreen toggle
- **Registry[T]** — Generic registry with priority-based backend selection
- **WebGPU Interfaces** — Device, Queue, Adapter, Surface interfaces
- **WebGPU Types** — Re-exports from [gputypes](https://github.com/gogpu/gputypes) (TextureFormat, etc.)

## Usage

### DeviceProvider Pattern

The `DeviceProvider` interface enables dependency injection of GPU capabilities:

```go
// In gogpu/gogpu - implements DeviceProvider
type App struct {
    device gpucontext.Device
    queue  gpucontext.Queue
}

func (app *App) Device() gpucontext.Device       { return app.device }
func (app *App) Queue() gpucontext.Queue         { return app.queue }
func (app *App) SurfaceFormat() gpucontext.TextureFormat { return app.format }
func (app *App) Adapter() gpucontext.Adapter     { return app.adapter }

// In gogpu/gg - uses DeviceProvider
func NewGPUCanvas(provider gpucontext.DeviceProvider) *Canvas {
    return &Canvas{
        device: provider.Device(),
        queue:  provider.Queue(),
    }
}
```

### Device Sharing (typed, zero `any`)

GPU accelerators (like gg's SDF pipeline) share the host device via typed interfaces:

```go
// Consumer gets typed device from provider
func (a *SDFAccelerator) SetDeviceProvider(dp gpucontext.DeviceProvider) {
    dev := dp.Device()                    // gpucontext.Device (minimal interface)
    wgpuDev, ok := dev.(*wgpu.Device)     // type assert for full wgpu API
    if ok {
        a.initWithSharedDevice(wgpuDev)
    }
}
```

The pattern follows Go's "accept interfaces, return structs":
- `gpucontext.Device` — minimal interface (type token)
- `*wgpu.Device` — concrete type, satisfies `gpucontext.Device` implicitly
- Consumer type-asserts when it needs the full API

### WindowProvider (for UI frameworks and rendering libraries)

The `WindowProvider` interface enables UI frameworks and rendering libraries to query
window dimensions (logical points) and DPI scale factor:

```go
// In gogpu/ui - uses WindowProvider for layout
func (ui *UI) Layout(wp gpucontext.WindowProvider) {
    w, h := wp.Size()           // logical points (DIP)
    scale := wp.ScaleFactor()   // 2.0 on Retina
    ui.root.Layout(w, h, scale)
}

// In gg/ggcanvas - auto-detects HiDPI from provider
func New(provider gpucontext.DeviceProvider, w, h int) (*Canvas, error) {
    scale := 1.0
    if wp, ok := provider.(gpucontext.WindowProvider); ok {
        scale = wp.ScaleFactor()
    }
    // allocate pixmap at physical resolution: w*scale x h*scale
}
```

### PlatformProvider (optional OS integration)

`PlatformProvider` exposes clipboard, cursor, and system preferences.
Not all hosts support it — use type assertion to check:

```go
// In gogpu/ui - cursor management
func (ui *UI) UpdateCursor(provider gpucontext.WindowProvider) {
    if pp, ok := provider.(gpucontext.PlatformProvider); ok {
        pp.SetCursor(gpucontext.CursorPointer) // hand cursor
    }
}

// In gogpu/ui - clipboard
func (ui *UI) Paste(provider gpucontext.WindowProvider) {
    if pp, ok := provider.(gpucontext.PlatformProvider); ok {
        text, err := pp.ClipboardRead()
        if err == nil {
            ui.focused.InsertText(text)
        }
    }
}

// In gogpu/ui - theme detection
func (ui *UI) DetectTheme(provider gpucontext.WindowProvider) {
    if pp, ok := provider.(gpucontext.PlatformProvider); ok {
        if pp.DarkMode() {
            ui.SetTheme(DarkTheme)
        }
    }
}
```

### EventSource (for UI frameworks)

`EventSource` enables UI frameworks to receive input events from host applications:

```go
// In gogpu/ui - uses EventSource
func (ui *UI) AttachEvents(source gpucontext.EventSource) {
    source.OnKeyPress(func(ev gpucontext.KeyEvent) {
        ui.focused.HandleKeyDown(ev.Key, ev.Mods)
    })

    source.OnMousePress(func(button gpucontext.MouseButton, x, y float64) {
        widget := ui.hitTest(x, y)
        widget.HandleMouseDown(button, x, y)
    })
}

// In gogpu/gogpu - implements EventSource
type App struct {
    keyHandlers []func(gpucontext.KeyEvent)
}

func (app *App) OnKeyPress(fn func(gpucontext.KeyEvent)) {
    app.keyHandlers = append(app.keyHandlers, fn)
}
```

On a key press the callback receives a `KeyEvent` with `Key`, `Mods`, `Pressed`, and `LayoutText` — the text the
active keyboard layout assigns to the press, with Shift applied, Caps Lock applied as the layout's locked case, and
Option/Meta, Alt, Ctrl and Command ignored; AltGr level-3 characters remain in `LayoutText` while `Mods` still
reports the full modifiers (shortcut and terminal policy data; control text such as Enter `"\r"`, Tab `"\t"` and
Escape `"\x1b"` is kept).
`LayoutText` is empty on release, for keys that have no layout text, and on platforms that do not report it;
committed text arrives through `OnTextInput` / `CharEvent`.

### IME Support (CJK Input)

`IMEState`, `IMEController` and the optional `IMEEventSource` enable Input Method Editor support for Chinese,
Japanese, Korean and other complex input. All text positions are UTF-8 byte offsets (`IMETextRange`), as in
Wayland text-input, GTK4 and winit:

```go
// In gogpu/ui - handle IME composition
func (input *TextInput) AttachIME(source gpucontext.EventSource) {
    source.OnIMECompositionStart(func() {
        input.showCompositionWindow()
    })

    source.OnIMECompositionUpdate(func(state gpucontext.IMEState) {
        // Composition text with its cursor (UTF-8 byte range; hidden when the IME asks)
        input.setCompositionText(state.CompositionText, state.Cursor, state.HasCursor())
    })

    source.OnIMECompositionEnd(func(committed string) {
        // Insert final text
        input.insertText(committed)
        input.hideCompositionWindow()
    })

    // Optional events, found by type assertion
    if ime, ok := source.(gpucontext.IMEEventSource); ok {
        ime.OnIMECanceled(input.clearComposition)
        ime.OnIMEDeleteSurrounding(input.deleteAroundCursor)
    }
}

// Enable IME and tell it where the caret is and what the field expects
func (input *TextInput) Focus(controller gpucontext.IMEController) {
    controller.SetIMEEnabled(true)
    controller.SetIMECursorArea(gpucontext.IMECursorArea{X: input.caretX, Y: input.caretY, Height: input.lineHeight})
    if controller.IMECapabilities().Has(gpucontext.IMECapabilityContentType) {
        controller.SetIMEContentType(gpucontext.ContentPurposeEmail, gpucontext.ContentHintCompletion)
    }
}
```

### Texture Interface

`Texture` provides a minimal interface for GPU textures, enabling sharing between packages:

```go
// Texture is a minimal interface for GPU textures
type Texture interface {
    Width() int
    Height() int
}

// TextureDrawer can draw textures (implemented by renderers)
type TextureDrawer interface {
    DrawTexture(tex Texture, x, y float32) error
    DrawTextureEx(tex Texture, opts TextureDrawOptions) error
}

// TextureCreator can create textures from pixel data
type TextureCreator interface {
    CreateTexture(width, height int, pixels []byte) (Texture, error)
}
```

### TextureUpdater (Dynamic Content)

`TextureUpdater` enables efficient texture updates without recreating textures:

```go
// TextureUpdater updates existing texture pixel data (full upload)
type TextureUpdater interface {
    UpdateData(data []byte) error
}

// ImageDataLayout describes the memory layout of pixel data for region uploads.
// Mirrors W3C GPUTexelCopyBufferLayout at the application level.
type ImageDataLayout struct {
    BytesPerRow  int // 0 = tight packed (w * bytesPerPixel)
    RowsPerImage int // 0 = height (for 3D/array textures)
    Offset       int // byte offset into data
}

// TextureRegionUpdater uploads only a sub-rectangle (partial upload)
type TextureRegionUpdater interface {
    UpdateRegion(region image.Rectangle, data []byte, layout ImageDataLayout) error
}
```

`TextureRegionUpdater` enables incremental rendering — only dirty regions are uploaded to GPU instead of the full texture. For a 1080p@2x window, this reduces upload from ~33MB to a few KB per frame when only a small widget changes.

Usage in integration packages:

```go
// In gg/integration/ggcanvas - creates textures from CPU canvas
func (c *Canvas) Flush() (gpucontext.Texture, error) {
    pixels := c.pixmap.Pix()
    return c.creator.CreateTexture(c.width, c.height, pixels)
}

// In gogpu - implements TextureDrawer
func (ctx *Context) DrawTexture(tex gpucontext.Texture, x, y float32) error {
    return ctx.renderer.DrawTexture(tex, x, y)
}
```

### WindowChrome (frameless windows + fullscreen)

`WindowChrome` enables custom window chrome for frameless windows and runtime fullscreen toggle:

```go
// In gogpu/ui - custom title bar with hit testing
func (ui *UI) SetupFramelessWindow(provider gpucontext.WindowProvider) {
    if wc, ok := provider.(gpucontext.WindowChrome); ok {
        wc.SetFrameless(true)
        wc.SetHitTestCallback(func(x, y float64) gpucontext.HitTestResult {
            if y < 40 { // title bar height
                return gpucontext.HitTestCaption // enables window dragging
            }
            return gpucontext.HitTestClient
        })
    }
}

// Window controls
wc.Minimize()
wc.Maximize()       // toggles maximized/restored
wc.IsMaximized()    // for button icon state
wc.SetFullscreen(true)  // enter fullscreen (borderless on Win, native on macOS)
wc.IsFullscreen()       // query fullscreen state
wc.Close()
```

### Backend Registry

The `Registry[T]` provides thread-safe registration with priority-based selection:

```go
import "github.com/gogpu/gpucontext"

// Create registry with priority order
var backends = gpucontext.NewRegistry[Backend](
    gpucontext.WithPriority("vulkan", "dx12", "metal", "gles", "software"),
)

// Register backends (typically in init())
func init() {
    backends.Register("vulkan", NewVulkanBackend)
    backends.Register("software", NewSoftwareBackend)
}

// Get best available backend
backend := backends.Best()

// Or get specific backend
vulkan := backends.Get("vulkan")

// Check availability
if backends.Has("vulkan") {
    // Vulkan is available
}

// List all available
names := backends.Available() // ["vulkan", "software"]
```

## Dependency Graph

```
                   gputypes (ZERO deps)
                 All WebGPU types (100+)
                          │
                          ▼
                   gpucontext
                  (imports gputypes)
          DeviceProvider, WindowChrome,
          WindowProvider, PlatformProvider,
          EventSource, Texture, Registry
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
        gogpu            gg              ui
     (implements)      (uses)         (uses)
          │
          ▼
       wgpu/hal
```

## Ecosystem

| Package | Description |
|---------|-------------|
| [gogpu/gogpu](https://github.com/gogpu/gogpu) | Graphics framework, implements DeviceProvider |
| [gogpu/gg](https://github.com/gogpu/gg) | 2D graphics, uses DeviceProvider |
| [gogpu/wgpu](https://github.com/gogpu/wgpu) | Pure Go WebGPU implementation |
| [born-ml/born](https://github.com/born-ml/born) | ML framework, implements & uses |

## Star History

<a href="https://starhistory.io">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.starhistory.io/png?repos=gogpu/gpucontext&style=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.starhistory.io/png?repos=gogpu/gpucontext&style=professional" />
   <img alt="Star History Chart" src="https://api.starhistory.io/png?repos=gogpu/gpucontext" width="800" />
 </picture>
</a>

## License

MIT License — see [LICENSE](LICENSE) for details.
