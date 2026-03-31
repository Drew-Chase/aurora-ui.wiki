# Layout

The `aurora_widgets::layout` module provides layout containers for arranging child widgets. All layout widgets use the owned-self builder pattern and implement the `Widget` trait.

## When to Use Each Layout

| Layout | Use when you need to... |
|---|---|
| `Column` | Stack children vertically (top to bottom) |
| `Row` | Stack children horizontally (left to right) |
| `Stack` | Layer children on top of each other (z-order) |
| `Positioned` | Place a child at an exact coordinate (absolute/fixed) |
| `ScrollView` | Scroll through content taller than the viewport |

**Column and Row** are your primary layout tools. Use them for any linear arrangement of widgets — forms, toolbars, lists, sidebars.

**Stack** is for overlapping content: floating badges, overlays, layered decorations. Children paint in order, so the last child renders on top.

**Positioned** is for breaking out of normal flow. Wrap a child in `Positioned::fixed(...)` to pin it relative to the window, or `Positioned::absolute(...)` to pin it relative to its parent. Use inside a `Stack`.

**ScrollView** is for content that overflows its container. It clips the child to a viewport, offsets it by the scroll amount, and shows a draggable scrollbar. See the dedicated [ScrollView](ScrollView) page for full documentation.

## Justify and Align

Both `Column` and `Row` accept `Justify` and `Align` to control how children are distributed.

**Justify** controls the main axis (vertical for Column, horizontal for Row):

```rust
pub enum Justify {
    Start,        // pack children at the start
    Center,       // center children in available space
    End,          // pack children at the end
    SpaceBetween, // distribute leftover space between children
}
```

**Align** controls the cross axis (horizontal for Column, vertical for Row):

```rust
pub enum Align {
    Start,   // align to start edge
    Center,  // center on cross axis
    End,     // align to end edge
    Stretch, // stretch to fill cross axis
}
```

## Flex Layout

Column and Row use a two-pass flex algorithm:

1. **Measure pass** — each child is laid out with the full content area. Children that return a size smaller than the available space are considered *fixed*; those that use the full available space are *flexible*.
2. **Distribute pass** — remaining space (after fixed children and spacing) is divided equally among flexible children, which are re-laid out with their share.

A child without an explicit `width` or `height` will typically consume all available space and become flexible. Set a fixed dimension to make it fixed-size.

## Column

Arranges children in a vertical stack. Created with `Column::new()` or the `col!()` macro.

```rust
pub struct Column {
    justify: Justify,   // default: Start
    align: Align,       // default: Start
    spacing: f32,       // default: 0.0
    padding: Edges,     // default: zero
    width: Option<u32>,
    height: Option<u32>,
}
```

### Builder Methods

| Method | Description |
|---|---|
| `child(widget)` | Append a child widget |
| `spacing(f32)` | Gap between children (pixels) |
| `padding(Edges)` | Inner padding around content area |
| `justify(Justify)` | Main axis (vertical) distribution |
| `align(Align)` | Cross axis (horizontal) alignment |
| `width(u32)` | Fixed width override |
| `height(u32)` | Fixed height override |

### Example

```rust
use aurora_ui::prelude::*;

col!()
    .spacing(10.0)
    .padding(Edges::all(20.0))
    .justify(Justify::Center)
    .align(Align::Stretch)
    .child(BoxWidget::new().height(50).background_color(Color::RED))
    .child(BoxWidget::new().height(50).background_color(Color::BLUE))
    .child(BoxWidget::new().height(50).background_color(Color::GREEN))
```

## Row

Arranges children in a horizontal stack. Created with `Row::new()` or the `row!()` macro.

```rust
pub struct Row {
    justify: Justify,   // default: Start
    align: Align,       // default: Start
    spacing: f32,       // default: 0.0
    padding: Edges,     // default: zero
    width: Option<u32>,
    height: Option<u32>,
}
```

### Builder Methods

Same as [Column](#column), but `justify` controls the horizontal axis and `align` controls the vertical axis.

### Example

```rust
use aurora_ui::prelude::*;

row!()
    .spacing(10.0)
    .height(100)
    .child(BoxWidget::new().background_color(Color::RED))
    .child(BoxWidget::new().background_color(Color::BLUE))
    .child(BoxWidget::new().background_color(Color::GREEN))
```

## Stack

Layers children on top of each other. All children share the same bounds (the Stack's content area minus padding). Children paint in insertion order — the last child renders on top.

```rust
pub struct Stack {
    padding: Edges,       // default: zero
    width: Option<f32>,
    height: Option<f32>,
}
```

### Builder Methods

| Method | Description |
|---|---|
| `child(widget)` | Add a child layer (last added paints on top) |
| `padding(Edges)` | Inner padding around content area |
| `width(f32)` | Fixed width override |
| `height(f32)` | Fixed height override |

### Size Behavior

A Stack reports `Size::zero()` if all its children are zero-sized (e.g. all absolutely/fixed positioned) and no explicit width/height is set. This prevents empty Stacks from consuming layout space.

### Example

```rust
use aurora_ui::aurora_widgets::layout::stack::Stack;

Stack::new()
    .child(BoxWidget::new().background_color(Color::RED))   // bottom layer
    .child(BoxWidget::new().background_color(Color::BLUE))  // top layer
```

## Positioned

Wraps a single child and controls where it is placed. Used inside a `Stack` to position children at exact coordinates.

```rust
pub enum Position {
    Relative,       // normal flow (child paints at the rect it receives)
    Absolute(Point), // offset from parent origin
    Fixed(Point),    // offset from window origin (ignores parent rect)
}
```

### Constructors

| Constructor | Description |
|---|---|
| `Positioned::relative()` | Normal flow positioning |
| `Positioned::absolute(point)` | Position relative to parent origin |
| `Positioned::fixed(point)` | Position relative to window origin |

All constructors accept anything that implements `Into<Point>`, including `(f32, f32)` tuples.

### Builder Methods

| Method | Description |
|---|---|
| `child(widget)` | Set the positioned child |
| `width(f32)` | Fixed width override |
| `height(f32)` | Fixed height override |

### Layout Size

- `Relative` returns the child's natural size (participates in parent flow)
- `Absolute` and `Fixed` return `Size::zero()` (removed from flow)

### Example

```rust
use aurora_ui::aurora_widgets::layout::position::Positioned;
use aurora_ui::aurora_widgets::layout::stack::Stack;

Stack::new()
    .child(
        Positioned::fixed((20.0, 20.0))
            .child(BoxWidget::new().width(50).height(50).background_color(Color::RED))
    )
    .child(
        Positioned::absolute((40.0, 40.0))
            .child(BoxWidget::new().width(50).height(50).background_color(Color::BLUE))
    )
```

## RTL Layout

Aurora supports right-to-left (RTL) layout for languages like Arabic, Hebrew, and Urdu. The `TextDirection` enum in `aurora_core::direction` controls the inline flow direction.

### How direction flows

1. Set direction on the `App` builder: `App::new().text_direction(TextDirection::Rtl)` or use `App::new().system_locale()` (requires `i18n` feature) to auto-detect.
2. The `LayoutCtx` carries a `direction` field that is passed to every `Widget::layout()` call.
3. Layout containers read `ctx.direction` and adapt their behavior.

### Row behavior in RTL

- Children are placed **right-to-left** (first child at the right edge).
- `Justify::Start` packs children against the **right** edge.
- `Justify::End` packs children against the **left** edge.
- `Justify::Center` and `Justify::SpaceBetween` are symmetric and behave identically.

### Column behavior in RTL

- The main axis (vertical) is **unchanged**.
- Cross-axis alignment flips: `Align::Start` places children at the **right** edge, `Align::End` at the **left** edge.
- `Align::Center` and `Align::Stretch` are unaffected.

### Text alignment in RTL

- `Align::Start` maps to `cosmic_text::Align::Right` (instead of Left).
- `Align::End` maps to `cosmic_text::Align::Left` (instead of Right).
- `Align::Center` is unchanged.

### Example

```rust,ignore
use aurora_ui::prelude::*;

App::new()
    .text_direction(TextDirection::Rtl)
    .run(|window, _| {
        window.root(
            row!()
                .spacing(10.0)
                .child(Text::new("First"))   // appears at right
                .child(Text::new("Second"))  // appears left of first
                .child(Text::new("Third"))   // appears at left
        );
    })
    .unwrap();
```

## Combining Layouts

Layouts nest freely. A typical app structure:

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::layout::position::Positioned;
use aurora_ui::aurora_widgets::layout::stack::Stack;

col!()
    .spacing(10.0)
    .padding(Edges::all(10.0))
    .justify(Justify::Center)
    .align(Align::Center)
    .child(
        row!()
            .spacing(10.0)
            .height(100)
            .child(BoxWidget::new().background_color(Color::RED))
            .child(BoxWidget::new().background_color(Color::BLUE))
    )
    .child(
        Stack::new()
            .child(Positioned::fixed((20.0, 20.0)).child(
                BoxWidget::new().width(50).height(50).background_color(Color::GREEN)
            ))
    )
```
