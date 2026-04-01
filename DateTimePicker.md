# DateTimePicker

A combined date and time selection widget. The trigger button displays the current date and time as "YYYY-MM-DD HH:MM" text. When clicked, it opens an overlay dropdown containing a month-view calendar and time spinners below it.

## Usage

```rust
use aurora_widgets::components::date_time_picker::DateTimePicker;

DateTimePicker::new()
    .year(2026)
    .month(4)
    .day(1)
    .hour(14)
    .minute(30)
    .on_change(|year, month, day, hour, minute, second| {
        println!("{year}-{month:02}-{day:02} {hour:02}:{minute:02}:{second:02}");
    })
```

## Builder Methods

| Method | Description |
|--------|-------------|
| `year(i32)` | Set the initial year (default: 2026) |
| `month(u32)` | Set the initial month, 1-12 (default: 1) |
| `day(u32)` | Set the initial day, 1-31 (default: 1) |
| `hour(u8)` | Set the initial hour, 0-23 (default: 0) |
| `minute(u8)` | Set the initial minute, 0-59 (default: 0) |
| `second(u8)` | Set the initial second, 0-59 (default: 0) |
| `format_24h(bool)` | Use 24-hour time format (default: true) |
| `show_seconds(bool)` | Show seconds in the display and spinners (default: false) |
| `width(f32)` | Fixed width for the trigger button |
| `height(f32)` | Height of the trigger button (default: 40.0) |
| `background(Color)` | Trigger background color |
| `border_color(Color)` | Trigger border color |
| `corners(Corners)` | Trigger corner radii (default: 6.0) |
| `error(bool)` | Show error state with red border |
| `on_change(FnMut(i32, u32, u32, u8, u8, u8))` | Callback fired when date or time changes |

## 12-Hour Format

```rust
DateTimePicker::new()
    .hour(14)
    .minute(30)
    .format_24h(false)  // Displays "02:30 PM"
```

## With Seconds

```rust
DateTimePicker::new()
    .hour(9)
    .minute(15)
    .second(30)
    .show_seconds(true)  // Displays "09:15:30"
```

## Dropdown Behavior

- Clicking the trigger toggles the dropdown open/closed
- The dropdown contains a calendar (month view with navigation arrows) and time spinners
- Selecting a day updates the date immediately
- Time spinners wrap around (23 -> 0, 59 -> 0, etc.)
- Clicking outside the dropdown closes it

## Accessibility

When the `a11y` feature is enabled, the widget reports as a `Group` role with an "expanded" state matching the dropdown visibility.
