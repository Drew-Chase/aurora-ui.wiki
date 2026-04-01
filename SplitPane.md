# SplitPane

A resizable split view with two children separated by a draggable divider. Supports horizontal (left|right) and vertical (top|bottom) layouts with minimum size constraints, animated handle hover, and double-click to reset.

## Quick Start

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::components::split_pane::*;

SplitPane::new()
    .direction(SplitDirection::Horizontal)
    .ratio(0.5)
    .min_first(100.0)
    .min_second(100.0)
    .first(left_panel)
    .second(right_panel)
```

---

## Builder Methods

| Method | Type | Default | Description |
|---|---|---|---|
| `first(impl Widget)` | widget | `None` | First (left or top) child widget |
| `second(impl Widget)` | widget | `None` | Second (right or bottom) child widget |
| `direction(SplitDirection)` | enum | `Horizontal` | Split axis: `Horizontal` or `Vertical` |
| `ratio(f32)` | `f32` | `0.5` | Initial split ratio (0.0..1.0). Also sets `initial_ratio` |
| `min_first(f32)` | `f32` | `50.0` | Minimum pixel size for the first panel |
| `min_second(f32)` | `f32` | `50.0` | Minimum pixel size for the second panel |
| `handle_width(f32)` | `f32` | `6.0` | Drag handle width in pixels |
| `handle_color(Color)` | `Color` | `colors::border()` | Default handle color |
| `handle_hover_color(Color)` | `Color` | `colors::primary()` | Handle color when hovered or dragging |

## SplitDirection

```rust
pub enum SplitDirection {
    Horizontal, // Left | Right (vertical divider)
    Vertical,   // Top / Bottom (horizontal divider)
}
```

---

## Behavior

### Drag to Resize

Click and drag the handle to change the split ratio. The ratio is clamped so that neither panel shrinks below its minimum size (`min_first` / `min_second`).

### Double-Click to Reset

Double-click the handle to reset the ratio to `initial_ratio` (the value passed to `.ratio()` during construction).

### Handle Animation

The handle color transitions smoothly (0.12s ease-out cubic) between `handle_color` and `handle_hover_color` when the cursor enters or leaves the handle area. A centered dot pattern is drawn on the handle for visual affordance.

### Cursor

The cursor changes to a grab icon when hovering over the handle or during a drag.

---

## Layout

The split pane fills all available space. The handle width is subtracted from the total, and the remaining space is divided by the ratio:

- **First panel**: `available_axis * ratio` pixels
- **Handle**: `handle_width` pixels
- **Second panel**: `available_axis * (1 - ratio)` pixels

Both children are clipped to their respective regions.

---

## Examples

### Horizontal Split

```rust
SplitPane::new()
    .direction(SplitDirection::Horizontal)
    .ratio(0.3)
    .min_first(200.0)
    .min_second(300.0)
    .first(
        BoxWidget::new()
            .background_color(colors::muted())
            .padding(Edges::all(16.0))
            .child(Text::new("Sidebar"))
    )
    .second(
        BoxWidget::new()
            .padding(Edges::all(16.0))
            .child(Text::new("Main content"))
    )
```

### Vertical Split

```rust
SplitPane::new()
    .direction(SplitDirection::Vertical)
    .ratio(0.6)
    .min_first(100.0)
    .min_second(100.0)
    .first(
        BoxWidget::new()
            .padding(Edges::all(16.0))
            .child(Text::new("Editor"))
    )
    .second(
        BoxWidget::new()
            .background_color(colors::muted())
            .padding(Edges::all(16.0))
            .child(Text::new("Terminal"))
    )
```

### Custom Handle

```rust
SplitPane::new()
    .handle_width(8.0)
    .handle_color(Color::from_rgb(60, 60, 60))
    .handle_hover_color(Color::from_rgb(0, 120, 215))
    .first(panel_a)
    .second(panel_b)
```
