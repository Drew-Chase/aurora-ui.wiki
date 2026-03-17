# ScrollView

A scrollable container that clips its child to a viewport. It lives in the `aurora_widgets::layout::scrollview` module.

The child lays out at its natural height (given unlimited vertical space). During paint, the child is offset by the scroll amount and clipped to the viewport bounds. Mouse wheel events and scrollbar interaction adjust the offset. When content overflows, a customizable scrollbar track and thumb appear on the right edge.

## Quick Start

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::layout::scrollview::ScrollView;

ScrollView::new()
    .height(300.0)
    .child(
        col!()
            .spacing(4.0)
            .child(BoxWidget::new().height(100).background_color(Color::RED))
            .child(BoxWidget::new().height(100).background_color(Color::GREEN))
            .child(BoxWidget::new().height(100).background_color(Color::BLUE))
            .child(BoxWidget::new().height(100).background_color(Color::BLACK))
    )
```

## Defaults

| Property | Default |
|---|---|
| `width` | fills available width |
| `height` | fills available height |
| `padding` | `Edges::zero()` |
| `scroll_offset` | `0.0` |
| `scrollbar_width` | `6.0` px |
| `scrollbar_track_color` | `Color::TRANSPARENT` |
| `scrollbar_thumb_color` | `Color::new(0, 0, 0, 100)` (semi-transparent black) |
| `scrollbar_thumb_corners` | fully rounded (pill shape) |
| `min_thumb_height` | `20.0` px |

## Builder Methods

### Viewport

| Method | Description |
|---|---|
| `child(widget)` | Set the scrollable content |
| `width(f32)` | Fixed viewport width |
| `height(f32)` | Fixed viewport height |
| `padding(Edges)` | Inner padding around the viewport |
| `scroll_offset(f32)` | Initial scroll position in pixels |

### Scrollbar

| Method | Description |
|---|---|
| `scrollbar_width(f32)` | Width of the scrollbar track in pixels. Set to `0.0` to hide |
| `scrollbar_track_color(Color)` | Background color of the scrollbar track |
| `scrollbar_thumb_color(Color)` | Color of the draggable thumb |
| `scrollbar_thumb_corners(Corners)` | Corner radii for the thumb. Defaults to fully rounded |
| `min_thumb_height(f32)` | Minimum thumb size in pixels |

## How It Works

### Layout

ScrollView uses a two-pass layout:

1. **Probe pass** — the child is laid out at the full content width with unlimited height (`f32::MAX`) to measure its natural size.
2. **Overflow check** — if the child's height exceeds the viewport, the scrollbar width is subtracted from the content area.
3. **Final pass** — the child is re-laid out at the narrower width (only when a scrollbar is needed).

This ensures the child's content reflows correctly when the scrollbar appears.

### Clipping

During paint, the child is shifted upward by `scroll_offset` pixels and a clip rect is pushed onto the Canvas. Content that falls outside the viewport is not rendered. The scrollbar paints after the clip is popped, so it is never clipped.

### Scrollbar Geometry

The thumb height is proportional to the visible fraction of the content:

```
thumb_height = (viewport_height / child_height) * viewport_height
```

Clamped to `min_thumb_height` so it remains grabbable with very tall content.

The thumb position maps linearly from `scroll_offset`:

```
thumb_y = (scroll_offset / max_scroll) * (viewport_height - thumb_height)
```

### Interaction

| Input | Behavior |
|---|---|
| Mouse wheel | Scrolls by 40 px per line delta |
| Thumb drag | Click and drag the thumb — position tracks the mouse with no jump |
| Track click | Clicking the track (outside the thumb) jumps to that position |

Events are forwarded to the child with scroll-adjusted coordinates so hit testing works correctly for scrolled content.

## Styled Scrollbar Example

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::layout::scrollview::ScrollView;

ScrollView::new()
    .height(400.0)
    .padding(Edges::all(8.0))
    .scrollbar_width(10.0)
    .scrollbar_track_color(Color::from_rgb(240, 240, 240))
    .scrollbar_thumb_color(Color::from_rgb(160, 160, 160))
    .scrollbar_thumb_corners(Corners::all(5.0))
    .min_thumb_height(30.0)
    .child(
        col!()
            .spacing(8.0)
            .child(BoxWidget::new().height(200).background_color(Color::RED))
            .child(BoxWidget::new().height(200).background_color(Color::GREEN))
            .child(BoxWidget::new().height(200).background_color(Color::BLUE))
    )
```

## Hidden Scrollbar

Set `scrollbar_width(0.0)` to hide the scrollbar while keeping mouse wheel scrolling:

```rust
ScrollView::new()
    .scrollbar_width(0.0)
    .child(/* ... */)
```
