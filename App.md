# App

The `aurora_platform` crate provides cross-platform windowing, native window handles, and event loop management. It wraps [winit](https://crates.io/crates/winit) behind a builder-style API.

## Quick Start

```rust
use aurora_platform::app::App;

App::new()
    .title("Hello, Aurora")
    .size((800, 600))
    .run(|window, frame| {
        println!("Frame: {:?}", frame);
    })
    .expect("Failed to start application");
```

## App (Builder)

```rust
pub struct App {
    pub title: String,
    pub size: Size,
    pub min_size: Option<Size>,
    pub resizable: bool,
    pub decorations: bool,
    pub custom_titlebar: bool,
}
```

### Defaults

| Property | Default |
|---|---|
| `title` | `"Aurora App"` |
| `size` | 800 x 600 |
| `min_size` | `None` |
| `resizable` | `true` |
| `decorations` | `true` |
| `custom_titlebar` | `false` |

### Constructors

#### `App::new()`

Creates a new application builder with default settings.

### Builder Methods

All builder methods consume and return `self` for chaining.

#### `title(title)`

Sets the window title. Accepts anything that implements `Into<String>`.

#### `size(size)`

Sets the initial window size. Accepts anything that implements `Into<Size>`, including `(f32, f32)` and `(i32, i32)` tuples.

#### `width(width)` / `height(height)`

Sets just the width or height, leaving the other dimension unchanged.

#### `min_size(min_size)`

Sets the minimum window size. Accepts anything that implements `Into<Size>`.

#### `resizable(resizable)`

Enables or disables window resizing.

#### `decorations(decorations)`

Enables or disables OS window decorations (title bar, borders). This is a no-op if `custom_titlebar` is enabled.

#### `custom_titlebar(custom_titlebar)`

Enables a custom (chromeless) titlebar. When enabled, OS decorations are automatically disabled.

### `run(on_render) -> Result<ExitCode, AppError>`

Opens the window and enters the event loop. The `on_render` callback is invoked on every redraw with an [`AppWindow`](#appwindow) reference and the current [`FrameInfo`](#frameinfo).

Returns `ExitCode::SUCCESS` on clean shutdown, or an `AppError` on failure.

```rust
App::new()
    .title("My App")
    .size((1280, 720))
    .min_size((400, 300))
    .run(|window, frame| {
        // rendering logic
    })
    .expect("Failed to run app");
```

## AppWindow

Handle to the underlying OS window, provided to the render callback.

### Methods

#### `inner_size() -> Size`

Returns the inner (client-area) size in logical pixels.

#### `physical_size() -> Size`

Returns the outer size (including decorations) in logical pixels.

#### `scale_factor() -> f32`

Returns the display scale factor (e.g. `2.0` on Retina/HiDPI displays).

#### `request_redraw()`

Requests that the window be redrawn on the next frame.

#### `window_handle() -> Arc<winit::window::Window>`

Returns a shared reference to the underlying `winit` window. Useful for platform-specific integrations or passing to rendering backends.

## FrameInfo

Per-frame information passed to the render callback.

```rust
pub struct FrameInfo {
    pub width: u32,
    pub height: u32,
    pub scale_factor: f32,
}
```

| Field | Description |
|---|---|
| `width` | Drawable width in physical pixels |
| `height` | Drawable height in physical pixels |
| `scale_factor` | Display scale factor (e.g. `2.0` on HiDPI) |

## AppError

Errors that can occur when creating or running an application window.

```rust
pub enum AppError {
    WindowCreationFailed(String),
    EventLoopFailed(String),
}
```

| Variant | Cause |
|---|---|
| `WindowCreationFailed` | The OS refused to create the window |
| `EventLoopFailed` | The event loop encountered a fatal error |

`AppError` implements `Display`, `Debug`, and `Error`. It converts automatically from `winit::error::OsError` and `winit::error::EventLoopError`.
