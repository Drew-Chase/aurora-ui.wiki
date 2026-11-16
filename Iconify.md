# Iconify

The `aurora_iconify` crate generates a type-safe API for icon sets from [iconify.design](https://iconify.design) at compile time and embeds the icons you use as `&'static str` SVG strings. Over 200,000 icons from 150+ icon sets are available.

## Setup

Add `aurora_iconify` as a dependency:

```toml
[dependencies]
aurora_iconify = { path = "crates/aurora_iconify" }
```

## `icon_sets!` Macro

Declare which icon sets to include. The macro fetches each set's icon list from the Iconify API at compile time and generates a type-safe Rust API.

```rust
aurora_iconify::icon_sets!("mage", "lucide");
```

This generates:

- `Icon` struct with one method per icon set
- Per-set structs (e.g. `MageIcons`) with one method per icon
- `DynIconSet` enum for runtime set selection
- `.by_name()` methods for dynamic lookup

Every icon gets a method, so autocomplete covers the whole set, but only the icons your crate refers to are downloaded and embedded. Each set can optionally say what else to embed:

```rust
aurora_iconify::icon_sets!(
    "mage",                         // the icons this crate refers to
    "lucide": ["arrow-left", "x"],  // ...plus these, always
    "tabler": all,                  // every icon in the set
);
```

## Type-Safe Access

Each icon gets a generated method. Icon names are sanitized: hyphens become underscores, Rust keywords get an `_icon` suffix.

```rust
aurora_iconify::icon_sets!("mage");

let svg: &str = Icon::mage().calendar_2_fill();
// Returns: <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">...</svg>
```

Using a new icon needs nothing more than calling its method: the next build downloads and embeds it.

## Dynamic Access

### By name within a set

```rust
let svg: Option<&str> = Icon::mage().by_name("calendar-2-fill");
```

Use the original icon name (with hyphens), not the sanitized Rust identifier.

`by_name` finds the icons that are embedded: those called by method, those whose name appears in a string literal in your crate (as above), and those listed in `icon_sets!`. For a name that only exists at runtime, list the candidates or embed the whole set:

```rust
aurora_iconify::icon_sets!("lucide": ["arrow-left", "arrow-right"]);

let svg = Icon::lucide().by_name(&format!("arrow-{direction}"));
```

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

## Which Icons Get Embedded

A proc macro cannot see how its output is used, so `icon_sets!` reads the source text of the crate that invokes it (every `.rs` file under the package directory) and embeds any icon whose name or method name appears there. This deliberately includes too much rather than too little: a variable called `search` embeds the ~500-byte `search` icon.

The scan cannot see a reference when:

- another crate calls a re-exported `Icon` — only the crate containing `icon_sets!` is scanned
- the method name is assembled by a macro (e.g. `paste!`)
- the code lives outside the package directory (`#[path = "../shared.rs"]`) or in a non-`.rs` file pulled in with `include!`

In those cases, list the icons or use `"set": all`. Calling an accessor whose icon was not embedded panics with a message naming the icon and the fix.

## Caching

Downloads are cached in `target/.iconify-cache/` (override with the `ICONIFY_CACHE_DIR` environment variable):

- Icon name lists are refreshed after 7 days. If the API is unreachable, the expired list keeps being used.
- Downloaded icons are kept until the cache is deleted (`cargo clean` removes it).

A build only needs network access when it uses an icon that has not been downloaded before. If that download fails, the build fails for icons your code clearly asks for (`.icon_name()` calls, quoted names, the explicit list); a word that merely coincides with an icon name is skipped.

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
2. For each set, fetches the icon name list from `https://api.iconify.design/collection?prefix={set}` (cached for 7 days)
3. Scans the crate's `.rs` files for icon names and method names
4. Fetches SVG body data for those icons that are not cached yet from `https://api.iconify.design/{set}.json?icons={names}`
5. Constructs full SVG strings: `<svg xmlns="..." width="{w}" height="{h}" viewBox="0 0 {w} {h}">{body}</svg>`
6. Generates one method per icon in the set; embedded icons return their SVG from a single per-set string, the rest are stubs

With `"set": all`, steps 3–4 cover every icon, and the set is embedded from one cached file.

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
