# NumberInput

A numeric input widget with increment/decrement buttons, min/max clamping, and configurable step value. Lives in `aurora_widgets::components::number_input`.

## Builder API

```rust
NumberInput::new()
    .value(42.0)
    .min(0.0)
    .max(100.0)
    .step(1.0)
    .precision(0)
    .width(200.0)
    .on_change(|val| println!("{val}"))
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `value` | `f64` | `0.0` | Current numeric value |
| `min` | `f64` | `-f64::MAX` | Minimum allowed value |
| `max` | `f64` | `f64::MAX` | Maximum allowed value |
| `step` | `f64` | `1.0` | Increment/decrement step |
| `precision` | `u32` | `2` | Decimal places displayed |
| `width` | `Option<f32>` | `None` | Widget width (fills available if None) |
| `height` | `f32` | `40.0` | Widget height |
| `background` | `Color` | `colors::background()` | Background color |
| `border_color` | `Color` | `colors::input_border()` | Border color |
| `corners` | `Corners` | `Corners::all(6.0)` | Corner radii |
| `button_bg` | `Color` | `colors::muted()` | Button background |
| `button_hover_bg` | `Color` | `colors::accent()` | Button hover background |
| `text_color` | `Color` | `colors::foreground()` | Value text color |
| `disabled` | `bool` | `false` | Whether the input is disabled |
| `error` | `bool` | `false` | Whether to show error styling |

## Methods

### `.value(val)`

Sets the current numeric value.

```rust
NumberInput::new().value(42.0)
```

### `.min(val)` / `.max(val)`

Sets the minimum and maximum bounds. Values are clamped on increment/decrement.

```rust
NumberInput::new().min(0.0).max(100.0)
```

### `.step(val)`

Sets the step amount for each increment or decrement.

```rust
NumberInput::new().step(0.5)
```

### `.precision(n)`

Sets the number of decimal places displayed.

```rust
NumberInput::new().precision(0) // shows "42"
NumberInput::new().precision(2) // shows "42.00"
```

### `.on_change(f)`

Sets the callback fired when the value changes.

```rust
NumberInput::new().on_change(|val| println!("new value: {val}"))
```

### `.disabled(bool)`

Disables the input, preventing all interaction.

```rust
NumberInput::new().disabled(true)
```

## Interaction

- Click the **-** button to decrement by `step`
- Click the **+** button to increment by `step`
- Use the **scroll wheel** while hovering to increment/decrement
- Values are clamped to `[min, max]` after every change

## Full Example

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::components::number_input::NumberInput;

fn main() {
    App::new()
        .title("NumberInput Example")
        .use_system_fonts()
        .font_options(FontOptions::new().family("Segoe UI"))
        .run(|window, _frame_info| {
            window.root(
                col!()
                    .spacing(16.0)
                    .align(Align::Center)
                    .justify(Justify::Center)
                    .child(
                        NumberInput::new()
                            .value(50.0)
                            .min(0.0)
                            .max(100.0)
                            .step(1.0)
                            .precision(0)
                            .width(200.0)
                            .on_change(|val| println!("Value: {val}"))
                    ),
            );
        })
        .expect("Failed to run app");
}
```
