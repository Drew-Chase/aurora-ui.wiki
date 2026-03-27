# Overlay Components

Floating UI elements that appear above the main content layer. All live in `aurora_widgets::components` and require the `text` feature.

Overlays render via `paint_overlay`, which runs after the entire widget tree is painted. This ensures overlays are never clipped by their parent's bounds.

---

## Tooltip

A small text popup that appears on hover.

```rust
Tooltip::new("Save your changes")
    .side(TooltipSide::Bottom)
    .offset(4.0)
    .child(button!("Save"))
```

| Method | Description |
|--------|-------------|
| `child(impl Widget)` | The trigger widget |
| `side(TooltipSide)` | `Top`, `Bottom`, `Left`, `Right`. Default: `Top` |
| `offset(f32)` | Gap between tooltip and trigger |
| `background(Color)` | Tooltip background color |
| `foreground(Color)` | Tooltip text color |
| `corners(Corners)` | Corner radii |
| `padding(Edges)` | Inner padding |

---

## Popover

A content panel that appears anchored to a trigger widget.

```rust
Popover::new()
    .trigger(button!("Open"))
    .content(
        col!()
            .spacing(8.0)
            .child(Text::new("Popover content"))
            .child(button!("Action"))
    )
    .side(PopoverSide::Bottom)
```

| Method | Description |
|--------|-------------|
| `trigger(impl Widget)` | Widget that opens the popover on click |
| `content(impl Widget)` | Popover body content |
| `open(bool)` | Control open state externally |
| `side(PopoverSide)` | `Top`, `Bottom`, `Left`, `Right`. Default: `Bottom` |
| `offset(f32)` | Gap between popover and trigger |
| `background(Color)` | Popover background |
| `border_color(Color)` | Border color |
| `corners(Corners)` | Corner radii |
| `padding(Edges)` | Inner padding |

---

## HoverCard

Similar to Popover but opens on hover instead of click.

```rust
HoverCard::new()
    .trigger(Text::new("@username"))
    .content(
        col!()
            .child(Text::new("Jane Doe"))
            .child(Text::new("Software Engineer"))
    )
```

---

## Dialog

A modal dialog with backdrop overlay.

```rust
Dialog::new()
    .open(show_dialog)
    .title("Confirm Delete")
    .content(Text::new("This action cannot be undone."))
    .footer(
        row!()
            .spacing(8.0)
            .child(button!("Cancel"))
            .child(button!("Delete").background_color(Color::from_hex(0xef4444, false)))
    )
```

| Method | Description |
|--------|-------------|
| `open(bool)` | Show or hide the dialog |
| `title(impl Into<String>)` | Dialog title |
| `content(impl Widget)` | Body content |
| `footer(impl Widget)` | Footer (typically action buttons) |
| `backdrop_color(Color)` | Semi-transparent backdrop color |
| `background(Color)` | Dialog background |
| `border_color(Color)` | Border color |
| `corners(Corners)` | Corner radii |
| `padding(Edges)` | Inner padding |
| `width(f32)` | Dialog width |

---

## DropdownMenu

A menu that appears from a trigger widget, with items and separators.

```rust
DropdownMenu::new()
    .trigger(button!("Actions"))
    .item("Cut", || println!("Cut"))
    .item("Copy", || println!("Copy"))
    .separator()
    .item("Delete", || println!("Delete"))
```

| Method | Description |
|--------|-------------|
| `trigger(impl Widget)` | Widget that opens the menu |
| `item(impl Into<String>, FnMut())` | Add a menu item with callback |
| `separator()` | Add a divider line |
| `item_height(f32)` | Height of each menu item |
| `width(f32)` | Menu width |
| `background(Color)` | Menu background |
| `hover_bg(Color)` | Item hover color |
| `corners(Corners)` | Corner radii |

---

## Select

A dropdown select box for choosing one option from a list.

```rust
Select::new()
    .placeholder("Choose a fruit")
    .option("Apple")
    .option("Banana")
    .option("Cherry")
    .selected(0)
    .on_change(|index| println!("Selected: {index}"))
```

| Method | Description |
|--------|-------------|
| `placeholder(impl Into<String>)` | Text when nothing selected |
| `option(impl Into<String>)` | Add a selectable option |
| `selected(usize)` | Initially selected index |
| `disabled(bool)` | Disable interaction |
| `width(f32)` | Fixed width |
| `height(f32)` | Trigger height |
| `item_height(f32)` | Dropdown item height |
| `on_change(FnMut(usize))` | Fires with selected index |

---

## Toast

A notification message that appears at the edge of the screen.

```rust
Toast::new("File saved successfully")
    .title("Success")
    .variant(ToastVariant::Success)
    .visible(true)
```

| Variant | Description |
|---------|-------------|
| `Default` | Neutral style |
| `Success` | Green/positive |
| `Error` | Red/negative |
| `Warning` | Yellow/caution |
| `Info` | Blue/informational |
