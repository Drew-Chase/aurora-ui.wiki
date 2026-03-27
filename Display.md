# Display Components

Visual components for presenting information. All live in `aurora_widgets::components` and require the `text` feature.

---

## Badge

A small status label. Supports semantic variants.

```rust
Badge::new("New")
    .variant(BadgeVariant::Success)
    .font_size(12.0)
    .corners(Corners::all(4.0))
```

| Variant | Description |
|---------|-------------|
| `Default` | Neutral/primary style |
| `Secondary` | Muted style |
| `Destructive` | Red/error style |
| `Outline` | Border only |
| `Success` | Green |
| `Warning` | Yellow |
| `Info` | Blue |

---

## Card

A bordered container with optional background and spacing between children.

```rust
Card::new()
    .child(Text::new("Card Title").font(FontOptions::new().size(18.0)))
    .child(Text::new("Card body text"))
    .padding(Edges::all(16.0))
    .corners(Corners::all(8.0))
    .spacing(8.0)
```

| Method | Description |
|--------|-------------|
| `child(impl Widget)` | Add a child |
| `background_color(Color)` | Fill color |
| `border_color(Color)` | Border color |
| `border_width(f32)` | Border thickness |
| `corners(Corners)` | Corner radii |
| `padding(Edges)` | Inner padding |
| `spacing(f32)` | Vertical gap between children |
| `width(f32)` / `height(f32)` | Fixed dimensions |

---

## Alert

A message box with title, description, and semantic variant.

```rust
Alert::new()
    .variant(AlertVariant::Warning)
    .title("Heads up")
    .description("This action cannot be undone.")
    .padding(Edges::all(16.0))
```

Variants: `Default`, `Destructive`, `Success`, `Warning`, `Info`

---

## Separator

A horizontal or vertical divider line.

```rust
Separator::new()  // horizontal by default

Separator::new()
    .orientation(SeparatorOrientation::Vertical)
    .thickness(2.0)
    .color(Color::from_hex(0xe4e4e7, false))
```

---

## Progress

A horizontal progress bar.

```rust
Progress::new()
    .value(0.65)           // 0.0 to 1.0
    .height(8.0)
    .corners(Corners::all(4.0))
    .color(Color::from_hex(0x3b82f6, false))
```

| Method | Description |
|--------|-------------|
| `value(f32)` | Progress 0.0–1.0 |
| `track_color(Color)` | Background track color |
| `color(Color)` | Fill color |
| `height(f32)` | Bar height |
| `width(f32)` | Fixed width |
| `corners(Corners)` | Corner radii |

---

## Spinner

An animated loading indicator. Requires the `animate` feature.

```rust
Spinner::new()  // uses default diameter and colors
```

| Method | Description |
|--------|-------------|
| `diameter(f32)` | Outer diameter |
| `thickness(f32)` | Stroke thickness |
| `color(Color)` | Spinner arc color |
| `track_color(Color)` | Background track color |

The spinner animates automatically via `needs_animation()`.

---

## Kbd

A keyboard key display (like `Ctrl`, `Shift+A`).

```rust
Kbd::new("Ctrl+S")
```

| Method | Description |
|--------|-------------|
| `font_size(f32)` | Label font size |
| `background_color(Color)` | Key background |
| `foreground_color(Color)` | Label color |
| `border_color(Color)` | Border color |
| `corners(Corners)` | Corner radii |

---

## Label

A simple text label, typically used alongside form inputs.

```rust
Label::new("Email address")
```

---

## Avatar

A circular user avatar, either showing initials or wrapping an image.

```rust
Avatar::new()
    .initials("JD")
    .size(40.0)
```

---

## Skeleton

A loading placeholder that shows a pulsing rectangle where content will appear.

```rust
Skeleton::new()
    .width(200.0)
    .height(20.0)
    .corners(Corners::all(4.0))
```

---

## Typography

Preset text styles for headings, paragraphs, and other typographic elements.

```rust
Typography::h1("Page Title")
Typography::h2("Section Title")
Typography::p("Body text paragraph.")
Typography::muted("Subtle helper text.")
```

---

## Empty

An empty-state placeholder with an optional message.

```rust
Empty::new()
    .title("No results")
    .description("Try adjusting your search.")
```

---

## AspectRatio

A container that maintains a fixed width-to-height ratio.

```rust
AspectRatio::new(16.0 / 9.0)
    .child(Image::new(my_image))
```
