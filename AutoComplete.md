# AutoComplete

A text input with suggestion dropdown. The user types free text while matching suggestions appear below. Selecting a suggestion fills the input. Lives in `aurora_widgets::components::autocomplete`.

## Builder API

```rust
AutoComplete::new()
    .placeholder("Search fruits...")
    .suggestion("Apple")
    .suggestion("Banana")
    .suggestion("Cherry")
    .max_suggestions(8)
    .width(300.0)
    .on_select(|idx| println!("selected: {idx}"))
    .on_change(|text| println!("typed: {text}"))
```

## Methods

### `.suggestion(label)`

Adds a single suggestion to the list.

```rust
AutoComplete::new()
    .suggestion("Apple")
    .suggestion("Banana")
```

### `.suggestions(vec)`

Sets all suggestions at once.

```rust
AutoComplete::new()
    .suggestions(vec!["Apple", "Banana", "Cherry"])
```

### `.text(text)`

Sets the initial input text.

```rust
AutoComplete::new().text("App")
```

### `.placeholder(text)`

Sets the placeholder text shown when the input is empty. Defaults to `"Search..."`.

```rust
AutoComplete::new().placeholder("Search fruits...")
```

### `.on_select(f)`

Fires when a suggestion is picked. Receives the index in the original suggestions list.

```rust
AutoComplete::new().on_select(|idx| println!("selected: {idx}"))
```

### `.on_change(f)`

Fires on every text change (character typed or deleted). Receives the current text.

```rust
AutoComplete::new().on_change(|text| println!("typed: {text}"))
```

### `.max_suggestions(n)`

Caps the number of visible suggestions in the dropdown. Defaults to `8`.

### `.error(bool)`

Enables or disables the error state (red border).

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `height` | `f32` | `40.0` | Input box height |
| `item_height` | `f32` | `36.0` | Height of each dropdown item |
| `max_suggestions` | `usize` | `8` | Max visible suggestions |
| `background` | `Color` | `background()` | Input background color |
| `border_color` | `Color` | `input_border()` | Border color |
| `hover_bg` | `Color` | `accent()` | Hovered item background |
| `corners` | `Corners` | `6.0` all | Corner radii |
| `padding` | `Edges` | `0, 12, 0, 12` | Input padding |
| `width` | `Option<f32>` | `None` | Fixed width (fills available if None) |
| `error` | `bool` | `false` | Error state (red border) |

## Filtering

Suggestions are filtered using case-insensitive substring matching. When the user types, only suggestions containing the typed text appear. The dropdown opens automatically when matches exist and the input is non-empty.

## Animation

The dropdown open/close is animated with CubicOut easing over 0.18 seconds, matching the Select widget animation.

## Full Example

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::components::autocomplete;

fn main() {
    App::new()
        .title("AutoComplete Example")
        .run(|window, _frame_info| {
            window.root(
                col!()
                    .spacing(10.0)
                    .align(Align::Center)
                    .justify(Justify::Center)
                    .child(
                        autocomplete::AutoComplete::new()
                            .placeholder("Search fruits...")
                            .suggestion("Apple")
                            .suggestion("Banana")
                            .suggestion("Cherry")
                            .suggestion("Date")
                            .suggestion("Elderberry")
                            .width(300.0)
                            .on_select(|idx| {
                                println!("Selected suggestion index: {idx}");
                            })
                            .on_change(|text| {
                                println!("Input changed: {text}");
                            }),
                    ),
            );
        })
        .expect("Failed to run app");
}
```
