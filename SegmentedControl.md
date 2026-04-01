# SegmentedControl

An iOS-style segmented toggle bar with a sliding pill indicator. The active segment is highlighted by an animated rounded pill that slides between segments. Lives in `aurora_widgets::components::segmented_control`.

## Usage

```rust
use aurora_ui::aurora_widgets::components::segmented_control::SegmentedControl;

SegmentedControl::new()
    .option("Day")
    .option("Week")
    .option("Month")
    .selected(0)
    .on_change(|idx| println!("selected: {idx}"))
```

## Builder API

```rust
SegmentedControl::new()
    .option("Day")                        // Add a segment option
    .option("Week")
    .option("Month")
    .selected(1)                          // Initially selected index (0-based)
    .width(400.0)                         // Fixed width (defaults to available)
    .height(36.0)                         // Overall height
    .background(colors::muted())          // Track background color
    .indicator_color(colors::background())// Indicator pill color
    .text_color(colors::foreground())     // Unselected text color
    .selected_text_color(colors::foreground()) // Selected text color
    .corners(Corners::all(6.0))           // Track corner radii
    .padding(3.0)                         // Inner padding around indicator
    .on_change(|idx| {})                  // Selection callback
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `options` | `Vec<String>` | `[]` | Segment labels |
| `selected` | `usize` | `0` | Currently selected index |
| `width` | `Option<f32>` | `None` | Fixed width; uses available if unset |
| `height` | `f32` | `36.0` | Overall control height |
| `background` | `Color` | `muted()` | Track background color |
| `indicator_color` | `Color` | `background()` | Sliding pill color |
| `text_color` | `Color` | `foreground()` | Unselected option text color |
| `selected_text_color` | `Color` | `foreground()` | Selected option text color |
| `corners` | `Corners` | `all(6.0)` | Track corner radii |
| `padding` | `f32` | `3.0` | Inner padding between track and indicator |

## Animation

The indicator pill animates with a 0.2s CubicOut easing when the selection changes. The animation interpolates both the x-position and width of the indicator.

## Layout

All segment options are divided into equal widths within the track. Text is centered within each segment.

## Interaction

- **Click segment**: Selects the clicked segment, animates the indicator, and fires `on_change`
- **Hover**: Shows pointer cursor over the control

## Accessibility

With the `a11y` feature enabled, the widget reports a `TabList` role.
