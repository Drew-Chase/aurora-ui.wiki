# App

The `aurora_platform` crate provides cross-platform windowing, native window handles, and event loop management. It wraps [winit](https://crates.io/crates/winit) behind a builder-style API.

## Quick Start

```rust
use aurora_platform::app::App;

App::new()
    .title("Hello, Aurora")
    .size((800, 600))
    .run(|window, frame| {
        window.draw(|canvas| {
            // draw with canvas
        });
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
    pub background_color: Color,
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
| `background_color` | `Color::WHITE` |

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

#### `background_color(color)`

Sets the background color used to clear the window before each frame. Accepts anything that implements `Into<Color>`. Defaults to `Color::WHITE`.

### `run(on_render) -> Result<(), AppError>`

Opens the window and enters the event loop. The `on_render` callback is invoked on every redraw with an [`AppWindow`](#appwindow) reference and the current [`FrameInfo`](#frameinfo).

The window is automatically cleared to `background_color` before each callback invocation, and `present()` is called after it returns.

```rust
App::new()
    .title("My App")
    .size((1280, 720))
    .min_size((400, 300))
    .background_color(Color::from_rgb(30, 30, 30))
    .run(|window, frame| {
        window.draw(|canvas| {
            // draw shapes on canvas
        });
    })
    .expect("Failed to run app");
```

## AppWindow

Handle to the underlying OS window and GPU context, provided to the render callback.

### Query Methods

#### `inner_size() -> Size`

Returns the inner (client-area) size in logical pixels.

#### `outer_size() -> Size`

Returns the outer size (including decorations) in physical pixels.

#### `scale_factor() -> f64`

Returns the display scale factor (e.g. `2.0` on Retina/HiDPI displays).

#### `window_handle() -> Arc<winit::window::Window>`

Returns a shared reference to the underlying `winit` window. Useful for platform-specific integrations or passing to rendering backends.

### Rendering Methods

#### `draw(f)`

Creates a [`Canvas`](Canvas) from the GPU buffer and passes it to the closure. This is the primary way to draw content.

```rust
window.draw(|canvas| {
    canvas.fill_rect(
        Rect::new(10.0, 10.0, 110.0, 60.0),
        Color::from_rgb(255, 0, 0),
    );
});
```

#### `clear(color)`

Clears the GPU buffer to the given color. Called automatically before each frame with the app's `background_color`.

#### `buffer_mut() -> &mut [u32]`

Returns a mutable reference to the raw pixel buffer. Prefer `draw()` for most use cases.

#### `present()`

Copies the buffer to the display surface. Called automatically after each frame callback.

#### `request_redraw()`

Requests that the window be redrawn on the next frame.

## FrameInfo

Per-frame information passed to the render callback.

```rust
pub struct FrameInfo {
    pub width: u32,
    pub height: u32,
    pub scale_factor: f64,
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
    GpuInitializationError(String),
}
```

| Variant | Cause |
|---|---|
| `WindowCreationFailed` | The OS refused to create the window |
| `EventLoopFailed` | The event loop encountered a fatal error |
| `GpuInitializationError` | The GPU backend could not be initialized |

`AppError` implements `Display`, `Debug`, and `Error`. It converts automatically from `winit::error::OsError` and `winit::error::EventLoopError`.
