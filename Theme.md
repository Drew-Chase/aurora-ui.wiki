# Theme

The theming system provides a centralized color palette for all widgets. Lives in the `aurora_theme` crate.

Widgets read colors from numbered **slots** (e.g., slot 0 = background, slot 1 = foreground). You can override the default palette by registering custom color profiles, and switch between profiles at runtime for light/dark theme support.

## Default Color Palette

The built-in palette provides 38 colors:

| Slot | Name | Default (Light) |
|------|------|-----------------|
| 0 | Background | `#ffffff` |
| 1 | Foreground | `#09090b` |
| 2 | Muted | `#f4f4f5` |
| 3 | Muted Foreground | `#71717a` |
| 4 | Border | `#e4e4e7` |
| 5 | Input Border | `#e4e4e7` |
| 6 | Ring (focus) | `#18181b` |
| 7 | Primary | `#18181b` |
| 8 | Primary Foreground | `#fafafa` |
| 9 | Secondary | `#f4f4f5` |
| 10 | Secondary Foreground | `#18181b` |
| 11 | Accent | `#f4f4f5` |
| 12 | Accent Foreground | `#18181b` |
| 13 | Destructive | `#ef4444` |
| 14 | Destructive Foreground | `#fafafa` |
| 15 | Success | `#22c55e` |
| 16 | Success Foreground | `#fafafa` |
| 17 | Warning | `#eab308` |

All component widgets (Button, Card, Alert, etc.) read from these slots automatically.

## Reading a Color

```rust
use aurora_theme::color;

let bg = color(0);  // background color for current profile
let fg = color(1);  // foreground color
```

## Custom Color Profiles

Register one or more color profiles (e.g., light and dark) at startup:

```rust
use aurora_theme::{register_colors, Color};

let light = vec![
    Color::from_hex(0xffffff, false),  // slot 0: background
    Color::from_hex(0x09090b, false),  // slot 1: foreground
    // ... all 38 slots
];

let dark = vec![
    Color::from_hex(0x09090b, false),  // slot 0: background
    Color::from_hex(0xfafafa, false),  // slot 1: foreground
    // ...
];

register_colors(vec![light, dark]);
```

## Switching Profiles

```rust
use aurora_theme::{set_profile, current_profile};

set_profile(0);  // light theme
set_profile(1);  // dark theme

let active = current_profile();  // returns current index
```

Profile state is thread-local — each thread maintains its own active profile index.

## JSON Theme Files

The `aurora_theming` crate provides a `config!()` macro for loading theme colors from JSON at compile time:

```rust
use aurora_theming::config;

config!("themes.json");
```

The JSON file maps slot names to hex colors for each profile.
