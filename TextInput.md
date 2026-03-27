# TextInput

A single-line text input field with cursor, selection, placeholder, and password mode. Lives in `aurora_widgets::text_input`. Requires the `text` feature.

Supports keyboard navigation via `tab_index`, clipboard (Ctrl+C/V/X), and undo (Ctrl+Z). Each instance gets a unique ID for focus management across `Composite` rebuilds.

## Quick Start

```rust
use aurora_ui::prelude::*;

TextInput::new()
    .placeholder("Enter your name")
    .width(300.0)
    .on_change(|text| println!("Value: {text}"))
    .on_submit(|| println!("Submitted!"))
```

## Builder Methods

| Method | Type | Description |
|---|---|---|
| `placeholder(impl Into<String>)` | `String` | Placeholder text shown when empty |
| `text(impl Into<String>)` | `String` | Initial text value |
| `password(bool)` | `bool` | Mask characters with bullets |
| `tab_index(u32)` | `u32` | Tab navigation order |
| `id(u64)` | `u64` | Explicit ID for focus persistence across rebuilds |
| `width(f32)` | `f32` | Fixed width |
| `height(f32)` | `f32` | Fixed height |
| `font(FontOptions)` | `FontOptions` | Font family, size, weight |
| `color(Color)` | `Color` | Text color |
| `placeholder_color(Color)` | `Color` | Placeholder text color |
| `background(Color)` | `Color` | Background color |
| `focused_background(Color)` | `Color` | Background when focused |
| `selection_bg(Color)` | `Color` | Selection highlight color |
| `selection_fg(Color)` | `Color` | Selected text color |
| `corners(Corners)` | `Corners` | Corner radii |
| `padding(Edges)` | `Edges` | Inner padding |
| `on_change(FnMut(&str))` | callback | Called when text changes |
| `on_submit(FnMut())` | callback | Called when Enter is pressed |
| `on_key(FnMut(&Key, &Modifiers))` | callback | Called on any key press |

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+A` | Select all |
| `Ctrl+C` | Copy selection |
| `Ctrl+V` | Paste from clipboard |
| `Ctrl+X` | Cut selection |
| `Ctrl+Z` | Undo |
| `Home` / `End` | Move cursor to start/end |
| `Shift+Arrow` | Extend selection |
| `Tab` / `Shift+Tab` | Move to next/previous field (via `tab_index`) |

## Example

```rust
use aurora_ui::prelude::*;

// Login form
col!()
    .spacing(12.0)
    .child(
        TextInput::new()
            .placeholder("Username")
            .tab_index(1)
            .width(280.0)
    )
    .child(
        TextInput::new()
            .placeholder("Password")
            .password(true)
            .tab_index(2)
            .width(280.0)
            .on_submit(|| println!("Login!"))
    )
```
