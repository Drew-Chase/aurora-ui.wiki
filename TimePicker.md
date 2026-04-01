# TimePicker

A time selection widget with columnar hour/minute spinners and optional seconds. Supports both 12-hour (AM/PM) and 24-hour formats. Lives in `aurora_widgets::components::time_picker`.

## Basic Usage

```rust
use aurora_ui::aurora_widgets::components::time_picker::TimePicker;

TimePicker::new()
    .hour(14)
    .minute(30)
    .on_change(|h, m, s| println!("Time: {h:02}:{m:02}:{s:02}"))
```

## Builder API

```rust
TimePicker::new()
    .hour(9)                    // Initial hour (0-23)
    .minute(15)                 // Initial minute (0-59)
    .second(30)                 // Initial second (0-59)
    .format_24h(false)          // Use 12-hour format with AM/PM
    .show_seconds(true)         // Show seconds spinner
    .width(200.0)               // Fixed width
    .height(40.0)               // Widget height
    .background(Color::...)     // Background color
    .border_color(Color::...)   // Border color
    .text_color(Color::...)     // Number text color
    .arrow_color(Color::...)    // Up/down arrow color
    .corners(Corners::all(6.0)) // Border radius
    .disabled(true)             // Disable interaction
    .error(true)                // Error state (red border)
    .on_change(|h, m, s| {})   // Value change callback
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `hour` | `u8` | `0` | Hour value (0-23 internally) |
| `minute` | `u8` | `0` | Minute value (0-59) |
| `second` | `u8` | `0` | Second value (0-59) |
| `format_24h` | `bool` | `true` | Use 24-hour display format |
| `show_seconds` | `bool` | `false` | Show seconds spinner |
| `width` | `Option<f32>` | auto | Widget width (auto-computed if not set) |
| `height` | `f32` | `40.0` | Widget height |
| `disabled` | `bool` | `false` | Disable all interaction |
| `error` | `bool` | `false` | Show error border (destructive color) |

## Layout

The widget displays fields in this order:

```
[HH] : [MM]              -- default (24h, no seconds)
[HH] : [MM] : [SS]       -- with show_seconds(true)
[HH] : [MM] AM/PM        -- with format_24h(false)
[HH] : [MM] : [SS] AM/PM -- both options enabled
```

Each field is 40px wide with 12px separators between them.

## Interaction

- **Click up arrow**: Increment the field value
- **Click down arrow**: Decrement the field value
- **Scroll wheel**: Changes the hovered field value (scroll up = increment, scroll down = decrement)
- **AM/PM click**: Toggle between AM and PM

Values wrap around at boundaries:
- Hours: 23 -> 0 (24h) or cycle through 1-12 display with AM/PM flip
- Minutes: 59 -> 0
- Seconds: 59 -> 0

## 12-Hour Mode

When `format_24h(false)` is set, the widget shows an AM/PM toggle. Internally, the hour is always stored as 0-23. The display converts:

| Internal | Display |
|---|---|
| 0 | 12 AM |
| 1-11 | 1-11 AM |
| 12 | 12 PM |
| 13-23 | 1-11 PM |

## Callback

The `on_change` callback receives the hour (0-23), minute (0-59), and second (0-59) as `u8` values:

```rust
TimePicker::new()
    .format_24h(false)
    .on_change(|hour, minute, second| {
        // hour is always 0-23 regardless of display format
        println!("{hour:02}:{minute:02}:{second:02}");
    })
```
