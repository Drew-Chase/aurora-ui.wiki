# Drag & Drop

Aurora's drag-and-drop system supports two modes: **internal** (widget-to-widget) dragging via `Draggable` + `DropZone`, and **external** OS file drops via `DropZone` alone. Both live in `aurora_widgets::interactables`.

The platform detects drag gestures automatically: when the cursor moves more than 4 px after a left-button press, a drag begins. `CursorIcon::Grabbing` is set while dragging.

## Quick Start

```rust
use aurora_ui::prelude::*;

// Source — wrap any widget to make it draggable
Draggable::new()
    .child(Text::new("Drag me"))
    .on_drag_end(|_origin, drop_pos| println!("dropped at {drop_pos:?}"))

// Target — wrap any widget to accept drops
DropZone::new()
    .child(Text::new("Drop here"))
    .on_drop(|pos| println!("received drop at {pos:?}"))

// OS file drops — no Draggable needed
DropZone::new()
    .child(Text::new("Drop files here"))
    .on_file_drop(|path, pos| println!("file: {} at {pos:?}", path.display()))
```

---

## Draggable

A wrapper that makes its child draggable. When the user presses and drags beyond the 4 px threshold, a semi-transparent ghost rectangle follows the cursor.

### Builder Methods

| Method | Type | Description |
|---|---|---|
| `child(impl Widget)` | widget | The widget to make draggable |
| `on_drag_start(FnMut(Point))` | callback | Fires once when drag begins. Receives the press position |
| `on_drag_move(FnMut(Point, Point))` | callback | Fires on every move. Receives `(origin, current)` |
| `on_drag_end(FnMut(Point, Point))` | callback | Fires when drag ends. Receives `(origin, release_position)` |
| `ghost_color(impl Into<Color>)` | `Color` | Ghost rectangle fill color. Default: `rgba(128, 128, 128, 160)` |
| `ghost_corners(Corners)` | `Corners` | Ghost rectangle corner radii. Default: `4.0` all |
| `show_ghost(bool)` | `bool` | Whether to render the ghost. Default: `true` |

### Ghost Preview

During a drag, a filled rounded rectangle is drawn in the overlay pass at the cursor position. The ghost matches the child's size and stays anchored to where within the widget the press started.

Disable it with `.show_ghost(false)` if you handle visual feedback yourself via `on_drag_move`.

```rust
Draggable::new()
    .ghost_color(Color::from_rgba(0, 120, 215, 100))
    .ghost_corners(Corners::all(8.0))
    .child(my_card)
```

---

## DropZone

A wrapper that accepts drag-and-drop payloads. Automatically highlights when a drag (internal or file) hovers over it.

### Builder Methods

| Method | Type | Description |
|---|---|---|
| `child(impl Widget)` | widget | The widget displayed inside the zone |
| `on_drop(FnMut(Point))` | callback | Fires when an internal drag lands in this zone |
| `on_drag_enter(FnMut())` | callback | Fires when a drag enters the zone bounds |
| `on_drag_leave(FnMut())` | callback | Fires when a drag leaves the zone bounds |
| `on_file_hover(FnMut(PathBuf, Point))` | callback | Fires while an OS file hovers over the zone |
| `on_file_drop(FnMut(PathBuf, Point))` | callback | Fires when an OS file is dropped on the zone |

### Hover Styling

The zone draws a highlight overlay when a drag is hovering. Customize with:

| Property | Type | Default | Description |
|---|---|---|---|
| `hover_color` | `Color` | `rgba(0, 120, 215, 40)` | Background fill during hover |
| `hover_border_color` | `Color` | `rgba(0, 120, 215, 200)` | Border color during hover |
| `hover_border_width` | `u32` | `2` | Border thickness in pixels |
| `hover_corners` | `Corners` | `4.0` all | Corner radii for the highlight |

```rust
DropZone::new()
    .hover_color(Color::from_rgba(50, 180, 50, 40))
    .hover_border_color(Color::from_rgba(50, 180, 50, 200))
    .hover_border_width(3)
    .hover_corners(Corners::all(8.0))
    .child(my_target_widget)
```

---

## How It Works

### Internal Drag Lifecycle

1. User presses left mouse button inside a `Draggable` — the platform records the press position
2. Cursor moves beyond 4 px threshold — `DragEvent::DragStart { origin }` is dispatched to all widgets
3. Each subsequent move — `DragEvent::DragMove { origin, current }` dispatched; the `Draggable` updates its ghost, and `DropZone`s track enter/leave
4. Mouse released — `DragEvent::DragEnd { origin, current }` dispatched; the `DropZone` under the cursor fires `on_drop`

### OS File Drop Lifecycle

1. User drags file(s) from the OS file manager over the window — `FileDropEvent::FileHovered` dispatched
2. Cursor position is polled at ~60 fps via `GetCursorPos` (Windows) so `DropZone`s track hover continuously
3. File released — `FileDropEvent::FileDropped` dispatched with the file path and cursor position
4. Drag cancelled (file moved away) — `FileDropEvent::FileCancelled` dispatched

---

## Full Example

```rust
use aurora_ui::prelude::*;

fn main() {
    App::new()
        .title("Drag & Drop Example")
        .size((700, 500))
        .use_system_fonts()
        .run(move |window, _frame| {
            window.root(
                col!()
                    .spacing(16.0)
                    .padding(Edges::all(24.0))
                    // Draggable cards
                    .child(
                        row!()
                            .spacing(12.0)
                            .child(
                                Draggable::new()
                                    .ghost_color(Color::from_rgba(220, 50, 50, 100))
                                    .child(
                                        BoxWidget::new()
                                            .background_color(Color::from_rgb(220, 50, 50))
                                            .width(80).height(80)
                                            .corners(Corners::all(8.0))
                                    )
                            )
                    )
                    // Drop zones
                    .child(
                        row!()
                            .spacing(12.0)
                            .child(
                                DropZone::new()
                                    .on_drop(|pos| println!("dropped at {pos:?}"))
                                    .child(
                                        BoxWidget::new()
                                            .background_color(Color::from_rgba(0, 0, 0, 10))
                                            .width(180).height(100)
                                            .corners(Corners::all(8.0))
                                    )
                            )
                    )
                    // File drop zone
                    .child(
                        DropZone::new()
                            .hover_color(Color::from_rgba(50, 180, 50, 40))
                            .on_file_drop(|path, _pos| {
                                println!("file: {}", path.display());
                            })
                            .child(
                                BoxWidget::new()
                                    .background_color(Color::from_rgba(0, 0, 0, 8))
                                    .height(100)
                                    .corners(Corners::all(8.0))
                            )
                    ),
            );
        })
        .expect("Failed to run app");
}
```

See `examples/drag_drop_example/` for the full runnable demo.
