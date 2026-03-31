# App

The `aurora_platform` crate provides cross-platform windowing, native window handles, and event loop management. It wraps [winit](https://crates.io/crates/winit) behind a builder-style API.

## Quick Start

```rust,ignore
use aurora_ui::prelude::*;

App::new()
    .title("Hello, Aurora")
    .size((800, 600))
    .run(|window, frame| {
        window.draw(|canvas| {
            canvas.fill_rect(
                Rect::new(10.0, 10.0, 110.0, 60.0),
                Color::from_rgb(255, 0, 0),
            );
        });
    })
    .expect("Failed to start application");
```

## App (Builder)

```rust,ignore
pub struct App {
    pub title: String,
    pub size: Size,
    pub min_size: Option<Size>,
    pub resizable: bool,
    pub decorations: bool,
    pub custom_titlebar: bool,
    pub position: Option<WindowPosition>,
    pub monitor: WindowMonitor,
    pub background_color: Color,
    pub use_system_font: bool,
    #[cfg(feature = "text")]
    pub font_options: FontOptions,
    #[cfg(feature = "text")]
    pub fonts: Vec<&'static [u8]>,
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
| `position` | `None` (OS chooses) |
| `monitor` | `WindowMonitor::Primary` |
| `background_color` | `Color::WHITE` |
| `use_system_font` | `false` |
| `font_options` | All fields `None` (`text` feature) |
| `fonts` | Empty (`text` feature) |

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

#### `position(position)`

Sets the initial window position. Accepts a [`WindowPosition`](#windowposition) value.

```rust,ignore
App::new().position(WindowPosition::Center)
App::new().position(WindowPosition::At(Point::new(100.0, 200.0)))
```

#### `monitor(monitor)`

Selects which monitor to place the window on. Accepts a [`WindowMonitor`](#windowmonitor) value.

```rust,ignore
App::new().monitor(WindowMonitor::Primary)
App::new().monitor(WindowMonitor::Active)
App::new().monitor(WindowMonitor::Index(1))
```

#### `use_system_fonts()`

Enables system font discovery. The font manager will load fonts from system font directories.

#### `set_use_system_font(use_system_font)`

Same as `use_system_fonts()` but accepts a `bool`.

#### `locale(tag)`

Sets the BCP 47 locale tag (e.g. `"en-US"`, `"ar-SA"`, `"ja-JP"`). The locale is passed to the font system for locale-aware font fallback (e.g. CJK disambiguation).

```rust,ignore
App::new().locale("ja-JP")
```

#### `text_direction(direction)`

Sets the text direction for layout (LTR or RTL). Controls how `Row` children are ordered, how `Align::Start`/`End` resolve in `Column`, and how text alignment maps to physical left/right. Defaults to `TextDirection::Ltr`.

```rust,ignore
App::new().text_direction(TextDirection::Rtl)
```

#### `system_locale()` *(i18n feature)*

Detects the system locale and sets both `locale` and `text_direction` from it. Requires the `i18n` feature.

```rust,ignore
App::new().system_locale()
```

#### `background_color(color)`

Sets the background color used to clear the window before each frame. Accepts anything that implements `Into<Color>`. Defaults to `Color::WHITE`.

#### `font_options(font_options)` *(text feature)*

Sets global font defaults. Individual widgets can override these, and unset fields in widget `FontOptions` will inherit from these defaults via `resolve()`.

```rust,ignore
App::new().font_options(FontOptions::new().family("Roboto").size(16.0))
```

#### `font(bytes)` *(text feature)*

Registers embedded font bytes. Call multiple times to register multiple fonts. Accepts `&'static [u8]` (typically from `include_bytes!`).

```rust,ignore
App::new()
    .font(include_bytes!("Roboto-Regular.ttf"))
    .font(include_bytes!("Roboto-Bold.ttf"))
```

### `run(on_render) -> Result<(), AppError>`

Opens the window and enters the event loop. The `on_render` callback is invoked on every redraw with an [`AppWindow`](#appwindow) reference and the current [`FrameInfo`](#frameinfo).

The window is automatically cleared to `background_color` before each callback invocation, and `present()` is called after it returns.

```rust,ignore
App::new()
    .title("My App")
    .size((1280, 720))
    .min_size((400, 300))
    .background_color(Color::from_rgb(30, 30, 30))
    .run(|window, frame| {
        window.root(
            col!()
                .child(Text::new("Hello").font_size(24.0)),
        );
    })
    .expect("Failed to run app");
```

## WindowPosition

Specifies the initial position of the window.

```rust,ignore
pub enum WindowPosition {
    Center,
    At(Point),
}
```

| Variant | Description |
|---|---|
| `Center` | Center the window on the selected monitor |
| `At(Point)` | Position the window at a specific screen coordinate |

## WindowMonitor

Selects which monitor to place the window on.

```rust,ignore
pub enum WindowMonitor {
    Primary,    // default
    Active,
    Index(usize),
}
```

| Variant | Description |
|---|---|
| `Primary` | Use the primary monitor (default) |
| `Active` | Use the monitor with the currently focused window |
| `Index(usize)` | Use a specific monitor by index |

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

#### `root(widget)`

Sets the root widget tree. The widget is laid out and painted each frame. This is the primary way to build a widget-based UI.

```rust,ignore
window.root(
    col!()
        .child(Text::new("Hello").font_size(24.0)),
);
```

#### `draw(f)`

Creates a [`Canvas`](Canvas) from the GPU buffer and passes it to the closure. Use this for direct drawing without the widget system.

```rust,ignore
window.draw(|canvas| {
    canvas.fill_rect(
        Rect::new(10.0, 10.0, 110.0, 60.0),
        Color::from_rgb(255, 0, 0),
    );
});
```

#### `font_manager() -> &mut FontManager` *(text feature)*

Returns a mutable reference to the [`FontManager`](FontManager) for direct text operations.

#### `render_text(layout, x, y)` *(text feature)*

Renders a [`TextLayout`](TextLayout) directly to the window buffer at the given pixel coordinates.

#### `clear(color)`

Clears the GPU buffer to the given color. Called automatically before each frame with the app's `background_color`.

#### `buffer_mut() -> &mut [u32]`

Returns a mutable reference to the raw pixel buffer. Prefer `draw()` or `root()` for most use cases.

#### `present()`

Copies the buffer to the display surface. Called automatically after each frame callback.

#### `request_redraw()`

Requests that the window be redrawn on the next frame.

## FrameInfo

Per-frame information passed to the render callback.

```rust,ignore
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

```rust,ignore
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
