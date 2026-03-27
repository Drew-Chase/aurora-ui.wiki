# BoxWidget

A colored rectangle container that can hold a single child widget. Lives in `aurora_widgets::box_widget`. This is the most fundamental building block — a rectangle with optional background color, corner radii, padding, and a child.

## Quick Start

```rust
use aurora_ui::prelude::*;

BoxWidget::new()
    .width(200)
    .height(100)
    .background_color(Color::from_hex(0x1e293b, false))
    .corners(Corners::all(8.0))
    .padding(Edges::all(16.0))
    .child(Text::new("Hello"))
```

## Builder Methods

| Method | Type | Description |
|---|---|---|
| `width(u32)` | `u32` | Fixed width in pixels |
| `height(u32)` | `u32` | Fixed height in pixels |
| `background_color(Color)` | `Color` | Fill color. Default: `Color::TRANSPARENT` |
| `corners(Corners)` | `Corners` | Corner radii for rounded rectangle |
| `padding(Edges)` | `Edges` | Inner padding around the child |
| `child(impl Widget)` | `Box<dyn Widget>` | Single child widget |

## Properties

| Property | Default |
|---|---|
| `width` | fills available width |
| `height` | fills available height |
| `background_color` | `Color::TRANSPARENT` |
| `corners` | `Corners::zero()` (sharp) |
| `padding` | `Edges::zero()` |
| `child` | none |

## Example

```rust
use aurora_ui::prelude::*;

// Card-like container with rounded corners and padding
BoxWidget::new()
    .width(300)
    .height(200)
    .background_color(Color::WHITE)
    .corners(Corners::all(12.0))
    .padding(Edges::all(20.0))
    .child(
        col!()
            .spacing(8.0)
            .child(Text::new("Title").font(FontOptions::new().size(18.0)))
            .child(Text::new("Description text goes here."))
    )
```
