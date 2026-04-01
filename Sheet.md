# Sheet

A slide-in panel overlay that appears from the edge of the screen with a semi-transparent backdrop. When open, the panel slides in from the configured side using an animated transition.

Sheets are commonly used for navigation drawers, settings panels, detail views, and filter panels.

---

## Basic Usage

```rust
Sheet::new()
    .open(show_sheet)
    .side(SheetSide::Right)
    .child(
        col!()
            .padding(Edges::all(24.0))
            .spacing(16.0)
            .child(Text::new("Sheet Title").font_size(18.0))
            .child(Text::new("Sheet content goes here."))
    )
    .on_close(|| set_open(false))
```

---

## SheetSide

Controls which edge the panel slides in from.

| Variant | Description |
|---------|-------------|
| `Left` | Slides in from the left edge |
| `Right` | Slides in from the right edge (default) |
| `Top` | Slides in from the top edge |
| `Bottom` | Slides in from the bottom edge |

---

## API

| Method | Description |
|--------|-------------|
| `open(bool)` | Show or hide the sheet |
| `side(SheetSide)` | Which edge to slide from. Default: `Right` |
| `child(impl Widget)` | Panel content |
| `panel_width(f32)` | Panel width for `Left`/`Right` sides. Default: `400.0` |
| `panel_height(f32)` | Panel height for `Top`/`Bottom` sides. Default: `300.0` |
| `overlay_color(Color)` | Semi-transparent backdrop color |
| `panel_bg(Color)` | Panel background color |
| `on_close(FnMut())` | Callback when backdrop is clicked or Escape is pressed |
| `set_open(&mut self, bool)` | Imperative open/close (for use outside builder chain) |

---

## Animation

The sheet uses a 0.25-second CubicOut easing curve for both opening and closing. The backdrop fades in/out and the panel slides from off-screen to its final position.

---

## Interaction

- **Backdrop click**: Fires `on_close` and begins close animation
- **Escape key**: Fires `on_close` and begins close animation
- **Events inside panel**: Forwarded to child widget
- **Events behind sheet**: Blocked while open (overlay captures all input)

---

## Overlay Rendering

Sheet renders via the overlay system (`paint_overlay` / `event_overlay`). Place it as a child of a `Stack` alongside your main content:

```rust
Stack::new()
    .child(main_content)
    .child(
        Sheet::new()
            .open(state.sheet_open)
            .side(SheetSide::Right)
            .child(sheet_content)
            .on_close(|| set_sheet_open(false))
    )
```

---

## Sides Example

```rust
// Left drawer
Sheet::new()
    .open(show_nav)
    .side(SheetSide::Left)
    .panel_width(280.0)
    .child(navigation_menu())
    .on_close(|| set_nav(false))

// Bottom panel
Sheet::new()
    .open(show_details)
    .side(SheetSide::Bottom)
    .panel_height(250.0)
    .child(detail_view())
    .on_close(|| set_details(false))
```
