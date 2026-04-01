# System Tray

Aurora UI supports system tray icons via the `tray` feature. Enabling `tray` automatically enables the `menu` feature for tray context menus.

## Feature Gate

Enable in `Cargo.toml`:

```toml
aurora_ui = { features = ["tray"] }
```

## Quick Start

```rust
use aurora_ui::prelude::*;

App::new()
    .title("My App")
    .tray(
        TrayConfig::new()
            .icon_rgba(icon_rgba, 32, 32)
            .tooltip("My App")
            .menu(
                NativeMenu::new()
                    .item(MenuItemBuilder::new("show", "Show Window").build())
                    .separator()
                    .item(MenuItemBuilder::new("quit", "Quit").build())
                    .on_item_click(|id| {
                        if id == "quit" {
                            std::process::exit(0);
                        }
                    }),
            )
            .on_click(|interaction| {
                println!("Tray: {interaction:?}");
            }),
    )
    .run(|window, _frame| { /* ... */ })
    .unwrap();
```

---

## TrayConfig

Configuration for a system tray icon. Attach it to `App::tray()`.

### Builder Methods

| Method | Description |
|--------|-------------|
| `icon_rgba(rgba, width, height)` | Set the tray icon from raw RGBA pixel data |
| `icon(bytes)` | Set the tray icon from PNG/JPEG bytes (requires `image` feature) |
| `tooltip(text)` | Hover tooltip text |
| `menu(NativeMenu)` | Right-click context menu (see [Native Menu](NativeMenu)) |
| `on_click(Fn(TrayInteraction))` | Click interaction handler |

### Icon

The tray icon can be set two ways:

**Raw RGBA data** (always available):

```rust
TrayConfig::new().icon_rgba(rgba_vec, 32, 32)
```

The `rgba` vector must be exactly `width * height * 4` bytes.

**Encoded image** (requires `image` feature):

```rust
TrayConfig::new().icon(include_bytes!("icon.png"))
```

### Context Menu

The tray context menu is a [`NativeMenu`](NativeMenu) that appears on right-click:

```rust
TrayConfig::new()
    .menu(
        NativeMenu::new()
            .item(MenuItemBuilder::new("show", "Show Window").build())
            .separator()
            .item(MenuItemBuilder::new("quit", "Quit").build())
            .on_item_click(|id| {
                println!("tray menu: {id}");
            }),
    )
```

---

## TrayInteraction

Describes how the user interacted with the tray icon.

```rust
pub enum TrayInteraction {
    Click,       // Single left-click
    DoubleClick, // Double left-click
    RightClick,  // Right-click (context menu usually opens automatically)
}
```

| Variant | Description |
|---------|-------------|
| `Click` | Single left-click on the tray icon |
| `DoubleClick` | Double left-click on the tray icon |
| `RightClick` | Right-click on the tray icon |

---

## Platform Notes

| Platform | Behavior | Dependencies |
|----------|----------|--------------|
| Windows | Notification area icon in the taskbar | None |
| macOS | Menu bar status item | None |
| Linux | App indicator tray icon | GTK3, libappindicator or libayatana-appindicator |

The tray icon is created after the event loop starts (in the `resumed` handler). On Linux, GTK must be available for the tray icon to appear.

---

## Full Example

See `examples/tray_menu_example/` for a complete runnable demo combining native menus and system tray.
