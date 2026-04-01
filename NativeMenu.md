# Native Menu

Aurora UI supports native OS menu bars via the `menu` feature. Menu bars use the operating system's native menu rendering -- they are not drawn by the Aurora widget system.

On macOS the menu bar is app-wide (at the top of the screen). On Windows and Linux it is attached per-window.

## Feature Gate

Enable in `Cargo.toml`:

```toml
aurora_ui = { features = ["menu"] }
```

## Quick Start

```rust
use aurora_ui::prelude::*;

App::new()
    .title("My App")
    .menu(
        NativeMenu::new()
            .submenu(
                SubmenuBuilder::new("File")
                    .item(
                        MenuItemBuilder::new("new", "New")
                            .accelerator(MenuAccelerator::new(MenuModifiers::ctrl(), 'N'))
                            .build(),
                    )
                    .separator()
                    .item(MenuItemBuilder::new("quit", "Quit").build())
                    .build(),
            )
            .on_item_click(|id| {
                match id {
                    "new" => println!("New file"),
                    "quit" => std::process::exit(0),
                    _ => {}
                }
            }),
    )
    .run(|window, _frame| { /* ... */ })
    .unwrap();
```

---

## NativeMenu

The root menu configuration. Attach it to `App::menu()` (primary window) or `WindowConfig::menu()` (secondary windows).

### Builder Methods

| Method | Description |
|--------|-------------|
| `submenu(NativeMenuItem)` | Appends a top-level submenu (e.g. "File", "Edit") |
| `item(NativeMenuItem)` | Appends any menu item to the top level |
| `separator()` | Appends a separator to the top level |
| `on_item_click(Fn(&str))` | Callback invoked with the string ID of the clicked item |

---

## Menu Items

Items are constructed via builders and composed into a `NativeMenuItem` enum:

### MenuItemBuilder

A regular clickable text item.

```rust
MenuItemBuilder::new("save", "Save")
    .enabled(true)                     // default: true
    .accelerator(MenuAccelerator::new(MenuModifiers::ctrl(), 'S'))
    .build()
```

| Method | Description |
|--------|-------------|
| `new(id, text)` | Creates a new item with a user-assigned string ID and display text |
| `enabled(bool)` | Whether the item is clickable. Default: `true` |
| `accelerator(MenuAccelerator)` | Keyboard shortcut displayed next to the item |
| `build()` | Produces a `NativeMenuItem::Item` |

### CheckMenuItemBuilder

A toggleable check item with a checkmark indicator.

```rust
CheckMenuItemBuilder::new("dark_mode", "Dark Mode")
    .checked(false)
    .build()
```

| Method | Description |
|--------|-------------|
| `new(id, text)` | Creates a new check item |
| `enabled(bool)` | Default: `true` |
| `checked(bool)` | Initial check state. Default: `false` |
| `accelerator(MenuAccelerator)` | Keyboard shortcut |
| `build()` | Produces a `NativeMenuItem::Check` |

### SubmenuBuilder

A nested submenu that can contain any mix of items, separators, and sub-submenus.

```rust
SubmenuBuilder::new("File")
    .item(MenuItemBuilder::new("new", "New").build())
    .separator()
    .item(
        SubmenuBuilder::new("Recent Files")
            .item(MenuItemBuilder::new("r1", "file1.txt").build())
            .build(),
    )
    .build()
```

| Method | Description |
|--------|-------------|
| `new(label)` | Creates a submenu with the given label |
| `enabled(bool)` | Default: `true` |
| `item(NativeMenuItem)` | Appends an item to the submenu |
| `separator()` | Appends a separator |
| `build()` | Produces a `NativeMenuItem::Submenu` |

### NativeMenuItem::Separator

A horizontal separator line. Use directly:

```rust
NativeMenuItem::Separator
```

### NativeMenuItem::Predefined

OS-provided menu items with platform-native text and behavior:

```rust
NativeMenuItem::Predefined(PredefinedItem::Quit)
```

| Variant | Description |
|---------|-------------|
| `Separator` | Horizontal divider |
| `About(name)` | "About" dialog with app name |
| `Quit` | Quit / Exit |
| `Undo` | Edit > Undo |
| `Redo` | Edit > Redo |
| `Cut` | Edit > Cut |
| `Copy` | Edit > Copy |
| `Paste` | Edit > Paste |
| `SelectAll` | Edit > Select All |
| `Minimize` | Window > Minimize |
| `CloseWindow` | Window > Close |
| `Fullscreen` | Window > Fullscreen |

Predefined items do not have user-assigned IDs -- they are handled by the OS.

---

## Keyboard Shortcuts

Attach keyboard accelerators to menu items:

```rust
MenuAccelerator::new(MenuModifiers::ctrl(), 'S')         // Ctrl+S
MenuAccelerator::new(MenuModifiers::ctrl_shift(), 'Z')   // Ctrl+Shift+Z
MenuAccelerator::new(MenuModifiers::meta(), 'Q')         // Cmd+Q (macOS) / Win+Q
MenuAccelerator::new(MenuModifiers::alt(), 'F')          // Alt+F
```

### MenuModifiers

| Constructor | Modifiers |
|-------------|-----------|
| `MenuModifiers::none()` | No modifiers |
| `MenuModifiers::ctrl()` | Ctrl |
| `MenuModifiers::ctrl_shift()` | Ctrl + Shift |
| `MenuModifiers::alt()` | Alt |
| `MenuModifiers::meta()` | Cmd (macOS) / Win (Windows) |
| `MenuModifiers::meta_shift()` | Cmd/Win + Shift |

You can also construct custom combinations:

```rust
MenuModifiers { ctrl: true, alt: true, shift: false, meta: false }
```

---

## Per-Window Menus

Secondary windows can have their own menu bars via `WindowConfig::menu()`:

```rust
let config = WindowConfig::new()
    .title("Editor")
    .menu(NativeMenu::new().submenu(/* ... */));

window.app_context().open_window(config, |w, _| { /* ... */ });
```

---

## Platform Notes

| Platform | Behavior |
|----------|----------|
| macOS | Single app-wide menu bar at the top of the screen |
| Windows | Per-window menu bar below the title bar |
| Linux | Per-window menu bar (requires GTK) |

---

## Full Example

See `examples/tray_menu_example/` for a complete runnable demo that combines native menus with system tray support.
