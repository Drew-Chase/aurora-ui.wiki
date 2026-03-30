# AuroraUI

AuroraUI is a cross-platform desktop UI framework for Rust that treats performance as a first-class constraint. Every subsystem — text rendering, widgets, animation, accessibility — is behind a feature gate. You pay only for what you use, in both binary size and startup time.

## Feature-Gated Philosophy

An app that only draws rectangles should not ship a font shaper. Text rendering alone adds ~1.5 MB (font shaping via rustybuzz), so it's behind the `text` feature flag.

### GPU Backends

| Feature        | Backend                        | Binary impact | Best for                     |
|----------------|--------------------------------|---------------|------------------------------|
| `software`     | softbuffer (GDI/CPU)           | ~0 KB         | Smallest binary, no GPU      |
| `opengl`       | glow (OpenGL 3.3)              | ~200 KB       | Fast startup, broad compat   |
| `wgpu_backend` | wgpu (Vulkan/Metal/DX12)       | ~2 MB         | Best rendering, future-proof |

### Content Features

| Feature    | What it adds                                            |
|------------|---------------------------------------------------------|
| `text`     | Font loading, shaping, text widgets, buttons            |
| `image`    | PNG/JPEG decoding and Image widget                      |
| `svg`      | SVG parsing, rasterization, and Svg widget               |
| `animate`  | Tweens, easing, keyframes, timelines, and presets        |

## Quick Start

```rust
use aurora_ui::prelude::*;

fn main() {
    App::new()
        .title("Hello, Aurora")
        .size((400, 300))
        .font(include_bytes!("Roboto-Regular.ttf"))
        .run(|window, _frame| {
            window.root(
                col!()
                    .spacing(10.0)
                    .align(Align::Center)
                    .justify(Justify::Center)
                    .child(Text::new("Hello, world!").font_size(24.0)),
            );
        })
        .expect("Failed to run app");
}
```

## Documentation

### Platform

- [App](App) — Application builder, windowing, and event loop

### Core

- [Color](Color) — Color utilities and color schemes
- [Rect](Rect), [Point](Point), [Size](Size) — Geometry primitives
- [Edges](Edges) — Edge insets (padding, margins, borders)
- [Corners](Corners) — Corner radii for rounded rectangles

### GPU

- [GpuContext](GpuContext) — GPU surface abstraction and backends

### Render

- [Canvas](Canvas) — 2D drawing API

### Text

- [FontManager](FontManager) — Font loading and management
- [TextLayout](TextLayout) — Text shaping, measurement, and rendering
- [Text](Text) — Text widget

### Widgets

- [Layout](Layout) — Column, Row, Stack, Positioned
- [ScrollView](ScrollView) — Scrollable viewport with scrollbar
- [Button](Button) — Styled button with any child content
- [Image](Image) — Raster image display (PNG, JPEG)
- [Composite](Composite) — Stateful composite widgets and `#[composite_widget]` macro
- [Drag & Drop](DragDrop) — Draggable widgets and drop zones

### Animation

- [Animation](Animation) — Tweens, easing, keyframes, timelines, and presets

### Integrations

- [Iconify](Iconify) — Compile-time icon embedding from iconify.design
- [Fonts](Fonts) — Compile-time Google Fonts embedding
