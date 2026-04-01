# DateRangePicker

A date range selection widget with a trigger button and dual side-by-side calendar dropdown. Click once to set the start date, click again to set the end date. If the end date is before the start date, they are automatically swapped.

## Usage

```rust
use aurora_ui::aurora_widgets::components::date_range_picker::DateRangePicker;

DateRangePicker::new()
    .left_month(2026, 4)
    .width(340.0)
    .on_change(|start, end| {
        println!("Range: {}-{}-{} to {}-{}-{}",
            start.0, start.1, start.2,
            end.0, end.1, end.2);
    })
```

## Builder Methods

| Method | Description |
|--------|-------------|
| `start_date(year: i32, month: u32, day: u32)` | Pre-select the start date |
| `end_date(year: i32, month: u32, day: u32)` | Pre-select the end date |
| `left_month(year: i32, month: u32)` | Set the initially displayed left calendar month |
| `width(f32)` | Fixed trigger width |
| `height(f32)` | Trigger height (default: 40.0) |
| `on_change(FnMut((i32,u32,u32), (i32,u32,u32)))` | Callback when a complete range is selected |
| `error(bool)` | Show error border styling |

## Behavior

- **Trigger**: Displays `"YYYY-MM-DD  ---  YYYY-MM-DD"` when a range is selected, or `"Pick a date range"` as placeholder.
- **Dropdown**: Two side-by-side month calendars. The left calendar shows the current view month, the right shows the next month.
- **Navigation**: Arrows on the far left and far right shift both calendars by one month.
- **Selection**: First click sets the start date, second click sets the end date. If the second click is before the first, they are swapped automatically.
- **Range highlight**: Days between start and end are highlighted with a translucent accent background. Start and end dates use a solid primary circle.
- **Close**: Clicking outside the dropdown closes it.

## Pre-selected Range

```rust
DateRangePicker::new()
    .start_date(2026, 4, 5)
    .end_date(2026, 4, 15)
    .left_month(2026, 4)
    .width(340.0)
```
