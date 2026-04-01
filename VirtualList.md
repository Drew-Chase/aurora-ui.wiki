# VirtualList

A virtualized list that only constructs and renders items within the visible viewport plus a configurable buffer zone. For datasets with thousands or millions of items, VirtualList renders only the ~15-25 visible items per frame instead of the entire dataset.

## Quick Start

```rust
use aurora_ui::prelude::*;

let scroll = ScrollState::new();

VirtualList::new(100_000, 36.0, |index| {
    Box::new(Text::new(format!("Item {index}")))
})
.height(400.0)
.scroll_state(scroll)
.on_select(|idx| println!("selected: {idx}"))
```

---

## How It Works

Each frame during the layout phase:

1. **Visible range**: Calculates which item indices are visible from the scroll offset and viewport height
2. **Buffer zone**: Expands the range by `buffer_count` items above and below (default: 5) for smooth scrolling
3. **Materialize**: Calls the builder closure for each index in the range to create widget instances
4. **Layout**: Calls `layout()` on each materialized widget with `(content_width, item_height)` available space

Items outside the visible range are never constructed, laid out, or painted.

---

## Builder Methods

| Method | Description | Default |
|--------|-------------|---------|
| `new(count, item_height, builder)` | Constructor: item count, fixed row height, builder closure | Required |
| `.width(f32)` | Widget width | Available width |
| `.height(f32)` | Viewport height | Available height |
| `.buffer_count(usize)` | Extra items above/below viewport | `5` |
| `.selected(Option<usize>)` | Currently selected item index | `None` |
| `.on_select(FnMut(usize))` | Callback when an item is clicked | None |
| `.scroll_state(ScrollState)` | Persistent scroll position across rebuilds | None |
| `.item_count(usize)` | Update total item count dynamically | Set in `new()` |
| `.hover_bg(Color)` | Background color for hovered items | `rgba(0,0,0,15)` |
| `.selected_bg(Color)` | Background color for selected item | `rgba(0,120,215,40)` |
| `.scrollbar_width(f32)` | Scrollbar width in pixels | `6.0` |
| `.scrollbar_thumb_color(Color)` | Scrollbar thumb color | `rgba(0,0,0,100)` |
| `.scrollbar_track_color(Color)` | Scrollbar track color | Transparent |

---

## ScrollState

Use `ScrollState` to persist the scroll position across Composite rebuilds:

```rust
let scroll = ScrollState::new();  // Create once, clone into Composite

VirtualList::new(1000, 36.0, |i| { /* ... */ })
    .scroll_state(scroll.clone())
```

`ScrollState` wraps an `Rc<Cell<f32>>` — cloning is cheap and all copies share the same offset value.

---

## DataTable Virtualization

`DataTable` also supports opt-in virtualization via `.viewport_height()`:

```rust
DataTable::new()
    .column("Name").column("Email")
    .row(vec!["Alice", "alice@example.com"])
    // ... thousands of rows ...
    .viewport_height(400.0)      // Enables virtualization
    .scroll_state(scroll.clone())
    .buffer_rows(5)
```

Without `.viewport_height()`, DataTable renders all rows (original behavior).

---

## Performance

With 100,000 items and a 400px viewport at 36px item height:
- **Visible items**: ~12
- **Buffer items**: ~10 (5 above + 5 below)
- **Total rendered per frame**: ~22 items (0.022% of dataset)

The builder closure is called fresh each layout pass. Keep it lightweight — construct widget structs, not expensive computations.

---

## Full Example

See `examples/virtual_list_example/` for a complete runnable demo with 100,000 items.
