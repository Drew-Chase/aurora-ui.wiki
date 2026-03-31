# Multi-Window

Aurora UI supports multiple windows with per-window render callbacks, parent-child relationships, modal dialogs, and cross-window messaging.

## Opening a Second Window

From inside any render callback, use `window.open_window()`:

```rust,ignore
use aurora_ui::prelude::*;

App::new()
    .title("Main Window")
    .run(|window, _frame| {
        window.root(
            col!()
                .child(button!("Open Settings").on_click(move |_| {
                    // Use app_context from within the callback
                }))
        );
    })
    .unwrap();
```

## WindowConfig

Secondary windows are configured with `WindowConfig`:

```rust,ignore
let config = WindowConfig::new()
    .title("Settings")
    .size((400, 300))
    .min_size((300, 200))
    .resizable(true)
    .background_color(Color::WHITE);
```

`WindowConfig` supports the same builder methods as `App` (title, size, min_size, decorations, custom_titlebar, position, monitor, background_color, locale, text_direction, font, font_options).

## AppContext

`AppContext` is available on every `AppWindow` via `window.app_context()`. It provides:

| Method | Description |
|--------|-------------|
| `open_window(config, callback)` | Opens a new window |
| `close_window(id)` | Closes a specific window |
| `send_message(target, msg)` | Sends a typed message to a window |
| `request_redraw(id)` | Requests a redraw for a window |

## Modal Windows

Open a modal that blocks input on its parent:

```rust,ignore
window.open_modal(
    WindowConfig::new().title("Confirm").size((300, 150)),
    |dialog, _frame| {
        dialog.root(/* dialog content */);
    },
);
```

When a modal child is open, the parent window ignores mouse and keyboard events. Closing the modal restores parent input.

## Window Lifecycle

- **Close**: `CloseRequested` removes the window from the window map
- **Children**: Closing a parent recursively closes all children
- **Exit behavior**: Controlled by `App::exit_on()`:
  - `ExitBehavior::LastWindowClosed` (default) — app exits when no windows remain
  - `ExitBehavior::PrimaryWindowClosed` — app exits when the primary window closes

## Cross-Window Messaging

Send typed messages between windows:

```rust,ignore
// Send from window A:
window.app_context().send_message(Some(target_id), "hello".to_string());

// Receive in window B's render callback:
for msg in window.drain_messages() {
    if let Some(text) = msg.downcast_ref::<String>() {
        println!("Received: {text}");
    }
}
```

## Window ID

Every window has a unique `WindowId`. Access via `window.id()`.
