# Canvas

The `Canvas` struct provides a 2D drawing API over a raw pixel buffer. It lives in the `aurora_render::canvas` module.

Canvas borrows a `&mut [u32]` buffer (typically from a `GpuContext`) and provides shape-drawing methods that write pixels directly. All coordinates are in physical pixels.

## Struct

```rust,ignore
pub struct Canvas<'a> {
    pub(crate) width: u32,
    pub(crate) height: u32,
    pub(crate) buffer: &'a mut [u32],
}
```

## Constructor

### `Canvas::new(width, height, buffer)`

Creates a canvas from a pixel buffer and its dimensions. The buffer is expected to be row-major with `width * height` entries, each pixel in `0x00RRGGBB` format.

```rust,ignore
let mut canvas = Canvas::new(width, height, gpu.buffer_mut());
```

## Methods

### `fill_rect(rect, color)`

Fills an axis-aligned rectangle with a solid color. Coordinates are clamped to the canvas bounds.

```rust,ignore
canvas.fill_rect(
    Rect::new(10.0, 10.0, 110.0, 60.0),
    Color::from_rgb(255, 0, 0),
);
```

Both `rect` and `color` accept any type that implements `Into<Rect>` and `Into<Color>` respectively.

### `fill_rounded_rect(rect, corners, color)`

Fills a rounded rectangle with per-corner radii. Uses CSS-style radius clamping — if adjacent corner radii exceed the available edge length, all radii are scaled proportionally so they fit.

A `Corners::is_zero()` check fast-paths to `fill_rect` when no rounding is needed.

```rust,ignore
canvas.fill_rounded_rect(
    Rect::new(10.0, 10.0, 110.0, 60.0),
    Corners::all(8.0),
    Color::from_rgb(0, 128, 255),
);
```

### `circle(position, size, radius, color)`

Draws a filled circle. Convenience wrapper around `fill_rounded_rect` that creates a square rect from the position and size, then rounds all corners with the given radius.

```rust,ignore
canvas.circle(Point::new(50.0, 50.0), 40.0, 20.0, Color::from_rgb(255, 255, 0));
```

### `stroke_rect(bounds, thickness, color)`

Draws a rectangular outline with the given pixel thickness. Only the border pixels are filled — the interior is untouched.

```rust,ignore
canvas.stroke_rect(
    Rect::new(10.0, 10.0, 110.0, 60.0),
    2,
    Color::from_rgb(255, 255, 255),
);
```

### `stroke_rounded_rect(bounds, corners, thickness, color)`

Draws a rounded rectangular outline. Uses the same CSS-style radius clamping as `fill_rounded_rect`. The inner edge uses radii shrunk by the stroke thickness. Falls back to `stroke_rect` when `corners.is_zero()`.

```rust,ignore
canvas.stroke_rounded_rect(
    Rect::new(10.0, 10.0, 110.0, 60.0),
    Corners::all(8.0),
    2,
    Color::from_rgb(255, 255, 255),
);
```
