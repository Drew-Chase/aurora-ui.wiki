# RichTextEditor

A simplified multi-line rich text editor with bold, italic, and underline formatting. Lives in `aurora_widgets::components::rich_text_editor`.

## Building an Editor

```rust
use aurora_ui::aurora_widgets::components::rich_text_editor::{RichTextEditor, TextSpan};

RichTextEditor::new()
    .placeholder("Write something...")
    .width(500.0)
    .height(250.0)
    .on_change(|text| println!("plain text: {text}"))
```

## Builder API

```rust
RichTextEditor::new()
    .spans(vec![                         // Initial formatted content
        TextSpan::plain("Hello "),
        TextSpan::new("world", true, false, false),  // bold
    ])
    .placeholder("Type here...")         // Placeholder when empty
    .toolbar(true)                       // Show formatting toolbar
    .width(500.0)                        // Fixed width
    .height(200.0)                       // Fixed height (includes toolbar)
    .font_size(14.0)                     // Content font size
    .background(Color::...)              // Background color
    .border_color(Color::...)            // Border color
    .toolbar_bg(Color::...)              // Toolbar background
    .text_color(Color::...)              // Content text color
    .corners(Corners::all(6.0))          // Corner radii
    .error(false)                        // Error state (red border)
    .on_change(|text| {})                // Fires with plain text on change
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `spans` | `Vec<TextSpan>` | `[]` | Document model with formatting |
| `toolbar` | `bool` | `true` | Show/hide formatting toolbar |
| `placeholder` | `String` | `"Type here..."` | Placeholder text |
| `width` | `Option<f32>` | `None` | Fixed width (fills available if None) |
| `height` | `f32` | `200.0` | Total height including toolbar |
| `font_size` | `f32` | `14.0` | Content text size |
| `error` | `bool` | `false` | Show error border |

## TextSpan

```rust
TextSpan::plain("Hello")                     // No formatting
TextSpan::new("Bold text", true, false, false)  // bold, italic, underline
```

## Toolbar

The toolbar displays three toggle buttons:

- **B** (Bold) -- toggles bold formatting
- **I** (Italic) -- toggles italic formatting
- **U** (Underline) -- toggles underline formatting

Active buttons are highlighted with the primary color. New text typed while a format is active inherits that formatting.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+B` | Toggle bold |
| `Ctrl+I` | Toggle italic |
| `Ctrl+U` | Toggle underline |
| `Left` / `Right` | Move cursor |
| `Home` / `End` | Jump to start / end |
| `Backspace` | Delete before cursor |
| `Delete` | Delete after cursor |
| `Enter` | Insert newline |

## Plain Text Extraction

Use `plain_text()` to get the content without formatting:

```rust
let editor = RichTextEditor::new().spans(vec![
    TextSpan::plain("Hello "),
    TextSpan::new("world", true, false, false),
]);
assert_eq!(editor.plain_text(), "Hello world");
```

## Accessibility

With the `a11y` feature enabled, the editor reports as a `MultilineTextInput` role with the placeholder as its label and the plain text as its value.
