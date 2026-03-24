# Iconify

The `aurora_iconify` crate fetches icons from [iconify.design](https://iconify.design) at compile time and embeds them as `&'static str` SVG strings. Over 200,000 icons from 150+ icon sets are available.

## Setup

Add `aurora_iconify` as a dependency:

```toml
[dependencies]
aurora_iconify = { path = "crates/aurora_iconify" }
```

## `icon_sets!` Macro

Declare which icon sets to include. The macro fetches icon data from the Iconify API at compile time and generates a type-safe Rust API.

```rust
aurora_iconify::icon_sets!("mage", "lucide");
```

This generates:

- `Icon` struct with one method per icon set
- Per-set structs (e.g. `MageIcons`) with one method per icon
- `DynIconSet` enum for runtime set selection
- `.by_name()` methods for dynamic lookup

## Type-Safe Access

Each icon gets a generated method. Icon names are sanitized: hyphens become underscores, Rust keywords get an `_icon` suffix.

```rust
aurora_iconify::icon_sets!("mage");

let svg: &str = Icon::mage().calendar_2_fill();
// Returns: <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">...</svg>
```

## Dynamic Access

### By name within a set

```rust
let svg: Option<&str> = Icon::mage().by_name("calendar-2-fill");
```

Use the original icon name (with hyphens), not the sanitized Rust identifier.

### By set name and icon name

```rust
let svg: Option<&str> = Icon::from_set("mage")
    .and_then(|set| set.by_name("calendar-2-fill"));
```

`from_set()` returns `Option<DynIconSet>` — `None` if the set wasn't included in the `icon_sets!` call.

## Multiple Icon Sets

```rust
aurora_iconify::icon_sets!("mage", "lucide", "tabler");

let a = Icon::mage().calendar_2_fill();
let b = Icon::lucide().calendar();
let c = Icon::tabler().calendar();
```

## Caching

Icon data is cached locally in `target/.iconify-cache/` for 7 days. On subsequent builds:

- If the cache is fresh, no API calls are made
- If the cache is stale, new data is fetched
- If the API is unreachable and a stale cache exists, the stale cache is used

## Name Sanitization

| Icon name | Rust method |
|---|---|
| `calendar-2-fill` | `calendar_2_fill()` |
| `arrow-left` | `arrow_left()` |
| `3d-rotate` | `_3d_rotate()` |
| `box` | `box_icon()` |

Hyphens and special characters become underscores. Names starting with digits get a `_` prefix. Rust keywords get an `_icon` suffix.

## How It Works

1. The `icon_sets!` proc macro runs at compile time
2. For each set, fetches the icon name list from `https://api.iconify.design/collection?prefix={set}`
3. Batch-fetches SVG body data from `https://api.iconify.design/{set}.json?icons={names}`
4. Constructs full SVG strings: `<svg xmlns="..." width="{w}" height="{h}" viewBox="0 0 {w} {h}">{body}</svg>`
5. Generates Rust code with each SVG embedded as a string literal
6. Caches the raw JSON response locally for 7 days

## Example

```rust
aurora_iconify::icon_sets!("mage");

fn main() {
    // Type-safe access
    let svg = Icon::mage().calendar_2_fill();
    println!("SVG length: {} bytes", svg.len());

    // Dynamic access
    let svg = Icon::mage().by_name("chart-fill");
    println!("Found: {}", svg.is_some());

    // Dynamic set + name
    let svg = Icon::from_set("mage")
        .and_then(|set| set.by_name("calendar-2-fill"));
    println!("Found: {}", svg.is_some());
}
```
