# Text

The `Text` struct is a widget for rendering styled text. It lives in the `aurora_widgets::text_widget` module.

Text uses the builder pattern for configuration and implements the [`Widget`](#widget-trait) trait so it can be composed with layout containers like `column!` and `row!`.

## Feature gate

The Text widget requires the `text` feature to be enabled on `aurora_widgets`.

## Struct

```rust
pub struct Text {
    pub text: String,
    pub font_size: f32,
    pub color: Color,
    pub padding: Edges,
    pub align: Align,
    pub(crate) text_layout: Option<TextLayout>,
}
```

### Defaults

| Property | Default |
|---|---|
| `text` | `""` (empty) |
| `font_size` | `16.0` |
| `color` | `Color::BLACK` |
| `padding` | `Edges::zero()` |
| `align` | `Align::Left` |

## Constructor

### `Text::new(text)`

Creates a new text widget with default styling. Accepts anything that implements `Into<String>`.

```rust
let label = Text::new("Hello, Aurora!");
```

## Builder Methods

All builder methods consume and return `self` for chaining.

### `font_size(font_size)`

Sets the font size in pixels.

```rust
Text::new("Title").font_size(32.0)
```

### `color(color)`

Sets the text color.

```rust
Text::new("Error").color(Color::from_rgb(255, 0, 0))
```

### `padding(padding)`

Sets padding around the text. Accepts an [`Edges`](Edges) value.

```rust
Text::new("Padded").padding(Edges::all(10.0))
```

### `align(align)`

Sets horizontal text alignment. Uses `cosmic_text::Align` (`Left`, `Center`, `Right`, `Justified`, `End`).

```rust
use aurora_text::cosmic_text::Align;

Text::new("Centered").align(Align::Center)
```

## Widget trait

Text implements the `Widget` trait:

- **`layout(available, ctx)`** — Creates a [`TextLayout`](TextLayout) using the widget's properties and the `FontManager` from the layout context. Returns the text size plus padding.
- **`paint(canvas, rect)`** — Draws the pre-shaped text at the widget's position using [`Canvas::draw_text`](Canvas).
- **`children()`** — Returns an empty slice (text is a leaf widget).

## Example

```rust
use aurora_platform::app::App;
use aurora_widgets::text_widget::Text;
use aurora_widgets::column;
use aurora_core::geometry::edges::Edges;

App::new()
    .title("Text Example")
    .font(include_bytes!("Roboto-Regular.ttf"))
    .run(|window, _| {
        window.root(
            column!()
                .spacing(10.0)
                .child(Text::new("Item 1").padding(Edges::symmetric(20.0, 20.0)))
                .child(Text::new("Item 2").padding(Edges::symmetric(20.0, 0.0)))
                .child(Text::new("Item 3"))
                .child(Text::new("Item 4"))
                .child(Text::new("Item 5").padding(Edges::symmetric(0.0, 20.0))),
        );
    })
    .expect("Failed to run app");
```
