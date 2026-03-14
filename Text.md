# Text

The `Text` struct is a widget for rendering styled text. It lives in the `aurora_widgets::text_widget` module.

Text uses the builder pattern for configuration and implements the [`Widget`](#widget-trait) trait so it can be composed with layout containers like `column!` and `row!`.

## Feature gate

The Text widget requires the `text` feature to be enabled on `aurora_widgets`.

## Struct

```rust
pub struct Text {
    pub text: String,
    pub font: FontOptions,
    pub color: Color,
    pub padding: Edges,
    pub align: Align,
    pub justify: Justify,
    pub width: Option<f32>,
    pub height: Option<f32>,
    pub text_layout: Option<TextLayout>,
    pub vertical_offset: f32,
}
```

### Defaults

| Property | Default |
|---|---|
| `text` | `""` (empty) |
| `font` | `FontOptions::default()` (all fields `None`) |
| `color` | `Color::BLACK` |
| `padding` | `Edges::zero()` |
| `align` | `Align::Start` |
| `justify` | `Justify::Start` |
| `width` | `None` |
| `height` | `None` |
| `vertical_offset` | `0.0` |

## Constructor

### `Text::new(text)`

Creates a new text widget with default styling. Accepts anything that implements `Into<String>`.

```rust
let label = Text::new("Hello, Aurora!");
```

## Builder Methods

All builder methods consume and return `self` for chaining.

### `font(font)`

Sets the full font options. See [`FontOptions`](#fontoptions).

```rust
Text::new("Styled").font(FontOptions::new().family("Roboto").size(20.0))
```

### `font_size(size)`

Sets the font size in pixels. Shorthand for setting `font.size`.

```rust
Text::new("Title").font_size(32.0)
```

### `font_family(family)`

Sets the font family name. Accepts anything that implements `Into<String>`.

```rust
Text::new("Mono").font_family("JetBrains Mono")
```

### `font_weight(weight)`

Sets the font weight. See [`FontWeight`](#fontweight).

```rust
Text::new("Bold text").font_weight(FontWeight::Bold)
```

### `bold()`

Shorthand for `.font_weight(FontWeight::Bold)`.

```rust
Text::new("Bold text").bold()
```

### `font_style(style)`

Sets the font style. See [`FontStyle`](#fontstyle).

```rust
Text::new("Italic text").font_style(FontStyle::Italic)
```

### `italic()`

Shorthand for `.font_style(FontStyle::Italic)`.

```rust
Text::new("Italic text").italic()
```

### `line_height(line_height)`

Sets a custom line height in pixels.

```rust
Text::new("Spaced").line_height(28.0)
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

Sets horizontal text alignment. Uses the `Align` enum (`Start`, `Center`, `End`, `Stretch`).

```rust
Text::new("Centered").align(Align::Center)
```

### `justify(justify)`

Sets vertical justification within the widget bounds. Uses the `Justify` enum (`Start`, `Center`, `End`, `SpaceBetween`).

```rust
Text::new("Vertically centered").justify(Justify::Center)
```

### `width(width)`

Sets an explicit width for the text widget in pixels. When set, text will wrap within this width.

```rust
Text::new("Wrapped text content").width(200.0)
```

### `height(height)`

Sets an explicit height for the text widget in pixels.

```rust
Text::new("Fixed height").height(48.0)
```

## Font Inheritance

`Text` stores font properties in a [`FontOptions`](#fontoptions) struct where all fields are `Option`. At layout time, unset fields are resolved against the app-level `FontOptions` (set via `App::font_options()`). This means you only need to specify overrides per widget:

```rust
// App sets global defaults
App::new()
    .font_options(FontOptions::new().family("Roboto").size(16.0))
    .run(|window, _| {
        window.root(
            col!()
                // Inherits family="Roboto", size=16.0
                .child(Text::new("Default font"))
                // Overrides size, inherits family="Roboto"
                .child(Text::new("Larger").font_size(24.0))
                // Overrides everything
                .child(Text::new("Custom").font(FontOptions::new().family("Mono").size(12.0))),
        );
    })
    .expect("Failed to run app");
```

## FontOptions

```rust
pub struct FontOptions {
    pub family: Option<String>,
    pub size: Option<f32>,
    pub weight: Option<FontWeight>,
    pub style: Option<FontStyle>,
    pub stretch: Option<FontStretch>,
    pub line_height: Option<f32>,
}
```

All fields default to `None`. The `resolve(&self, base: &FontOptions)` method fills in `None` fields from a base `FontOptions`.

### FontWeight

```rust
pub enum FontWeight {
    Thin,        // 100
    ExtraLight,  // 200
    Light,       // 300
    Normal,      // 400
    Medium,      // 500
    SemiBold,    // 600
    Bold,        // 700
    ExtraBold,   // 800
    Black,       // 900
}
```

### FontStyle

```rust
pub enum FontStyle {
    Normal,
    Italic,
    Oblique,
}
```

## Widget trait

Text implements the `Widget` trait:

- **`layout(available, ctx)`** — Creates a [`TextLayout`](TextLayout) using the widget's properties and the `FontManager` from the layout context. Resolves font options against the app-level defaults. Returns the text size plus padding.
- **`paint(canvas, rect)`** — Draws the pre-shaped text at the widget's position using [`Canvas::draw_text`](Canvas).
- **`children()`** — Returns an empty slice (text is a leaf widget).

## Example

```rust
use aurora_ui::prelude::*;

App::new()
    .title("Text Example")
    .font(include_bytes!("Roboto-Regular.ttf"))
    .run(|window, _| {
        window.root(
            col!()
                .spacing(10.0)
                .child(Text::new("Item 1").padding(Edges::symmetric(20.0, 20.0)))
                .child(Text::new("Item 2").bold())
                .child(Text::new("Item 3").font_size(24.0).align(Align::Center))
                .child(Text::new("Item 4").italic().color(Color::from_rgb(100, 100, 100)))
                .child(Text::new("Item 5").font_weight(FontWeight::Light)),
        );
    })
    .expect("Failed to run app");
```
