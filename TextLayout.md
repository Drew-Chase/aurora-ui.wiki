# TextLayout

The `TextLayout` struct handles text shaping, measurement, and glyph rendering. It lives in the `aurora_text::text_layout` module.

TextLayout wraps a [`cosmic_text::Buffer`](https://docs.rs/cosmic-text) to perform font shaping and layout, then provides a software rasteriser that alpha-blends glyphs into a raw `&mut [u32]` pixel buffer.

## Feature gate

TextLayout is part of the `aurora_text` crate and is available when the `text` feature is enabled on the main `aurora` crate.

## Struct

```rust
pub struct TextLayout {
    buffer: cosmic_text::Buffer,
    color: Color,
}
```

## Constructor

### `TextLayout::new(font_manager, text, font_size, color, align)`

Creates a new text layout. The text is immediately shaped using the given `FontManager`.

| Parameter | Type | Description |
|---|---|---|
| `font_manager` | `&mut FontManager` | Font system used for shaping |
| `text` | `&str` | The string to lay out |
| `font_size` | `f32` | Font size in pixels |
| `color` | `Color` | Text color |
| `align` | `Option<cosmic_text::Align>` | Horizontal alignment (`Left`, `Center`, `Right`, or `None` for default) |

```rust
let layout = TextLayout::new(
    &mut font_manager,
    "Hello, Aurora!",
    24.0,
    Color::WHITE,
    Some(cosmic_text::Align::Center),
);
```

## Methods

### `set_max_width(font_manager, width)`

Sets the maximum width for line wrapping. Text that exceeds this width is wrapped to the next line. Re-shapes the buffer after applying the constraint.

```rust
layout.set_max_width(&mut font_manager, 400.0);
```

### `size() -> Size`

Returns the bounding `Size` of the laid-out text. Width is the widest layout run; height extends to the bottom of the last line.

```rust
let size = layout.size();
println!("text is {}x{} px", size.width, size.height);
```

### `render(cache, font_manager, buffer, width, x_offset, y_offset)`

Rasterises every glyph into a raw pixel buffer. Pixels are in `0x00RRGGBB` format. Sub-pixel coverage is alpha-blended against the existing buffer contents.

| Parameter | Type | Description |
|---|---|---|
| `cache` | `&mut SwashCache` | Glyph image cache (reuse across frames) |
| `font_manager` | `&mut FontManager` | Font system for rasterisation |
| `buffer` | `&mut [u32]` | Destination pixel buffer (row-major) |
| `width` | `u32` | Buffer row stride in pixels |
| `x_offset` | `i32` | Horizontal offset in pixels |
| `y_offset` | `i32` | Vertical offset in pixels |

```rust
layout.render(
    &mut swash_cache,
    &mut font_manager,
    gpu.buffer_mut(),
    frame_info.width,
    10,
    20,
);
```

## Usage with Canvas

You can also render text through [`Canvas::draw_text`](Canvas), which delegates to `TextLayout::render` internally:

```rust
window.draw(|canvas| {
    canvas.draw_text(&layout, 10, 20);
});
```

## Usage with the Text widget

For most use cases, prefer the higher-level [`Text`](Text) widget which handles layout and painting automatically:

```rust
use aurora_widgets::text_widget::Text;

Text::new("Hello, Aurora!")
    .font_size(24.0)
    .color(Color::WHITE)
    .padding(Edges::all(10.0))
    .align(Align::Center)
```
