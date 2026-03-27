# ContentSwitch

Displays exactly one of N children based on a `selected` index. Lives in `aurora_widgets::layout::content_switch`. Only the selected child is laid out, painted, and receives events — the others are inert.

Use this for tab content panels, wizard steps, or any UI where only one view is visible at a time.

## Quick Start

```rust
use aurora_ui::prelude::*;

ContentSwitch::new()
    .item(Text::new("Page 1 content"))
    .item(Text::new("Page 2 content"))
    .item(Text::new("Page 3 content"))
    .selected(0)
```

## Builder Methods

| Method | Type | Description |
|---|---|---|
| `item(impl Widget)` | `Box<dyn Widget>` | Adds a child to the switch |
| `selected(usize)` | `usize` | Index of the child to display. Default: `0` |

## Example with Tabs

```rust
use aurora_ui::prelude::*;

// Pair with a Tabs widget for tab navigation
Tabs::new()
    .tab("Overview", Text::new("Overview content here"))
    .tab("Settings", Text::new("Settings content here"))
    .tab("About", Text::new("About content here"))
    .selected(0)
```

ContentSwitch is used internally by the `Tabs` component, but you can also use it directly when you need custom switching logic with a `Composite` widget managing the selected index.
