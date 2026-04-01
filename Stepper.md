# Stepper

A step-by-step wizard / progress indicator. Displays a sequence of labeled steps with connecting lines and numbered circles. Lives in `aurora_widgets::components::stepper`.

## Basic Usage

```rust
use aurora_ui::aurora_widgets::components::stepper::{Stepper, StepperOrientation};

Stepper::new()
    .step("Account")
    .step("Profile")
    .step("Review")
    .current(1)
```

## Builder API

```rust
Stepper::new()
    .step("Create account")          // Add a step label
    .step("Set up profile")
    .step("Confirmation")
    .current(1)                       // Active step (0-based)
    .orientation(StepperOrientation::Vertical)
    .step_size(32.0)                  // Circle diameter
    .spacing(8.0)                     // Gap between circle and label
    .completed_color(colors::primary())
    .current_color(colors::primary())
    .upcoming_color(colors::muted())
    .text_color(colors::foreground())
    .line_color(colors::border())
    .width(400.0)                     // Fixed width
    .clickable(true)                  // Allow clicking steps
    .on_step_click(|idx| println!("Clicked step {idx}"))
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `steps` | `Vec<String>` | `[]` | Step labels added via `.step()` |
| `current` | `usize` | `0` | Active step index (0-based), clamped to range |
| `orientation` | `StepperOrientation` | `Horizontal` | Layout direction |
| `step_size` | `f32` | `32.0` | Circle diameter in pixels |
| `spacing` | `f32` | `8.0` | Gap between circle and label |
| `completed_color` | `Color` | `primary()` | Fill color for completed step circles |
| `current_color` | `Color` | `primary()` | Fill color for the current step circle |
| `upcoming_color` | `Color` | `muted()` | Border/text color for upcoming steps |
| `text_color` | `Color` | `foreground()` | Label text color |
| `line_color` | `Color` | `border()` | Connecting line color for incomplete segments |
| `width` | `Option<f32>` | `None` | Fixed width (uses available width if unset) |
| `clickable` | `bool` | `false` | Whether clicking step circles fires a callback |

## Step States

Each step is rendered based on its relationship to `current`:

| State | Circle | Content | Line before |
|---|---|---|---|
| **Completed** (index < current) | Filled `completed_color` | Checkmark | `completed_color` |
| **Current** (index == current) | Filled `current_color` | White number | `completed_color` |
| **Upcoming** (index > current) | Outlined `upcoming_color` | Muted number | `line_color` |

## Orientation

- **Horizontal**: Circles spread evenly across the width, labels below circles, connecting lines between circles horizontally.
- **Vertical**: Circles stacked top-to-bottom, labels beside circles (to the right), connecting lines between circles vertically.

## Interaction

When `clickable(true)` is set, clicking on any step circle fires the `on_step_click` callback with the step index:

```rust
Stepper::new()
    .step("Step 1")
    .step("Step 2")
    .step("Step 3")
    .current(0)
    .clickable(true)
    .on_step_click(|idx| println!("Navigated to step {idx}"))
```
