# Iconify

The `aurora_iconify` crate gives type-safe access to icons from [iconify.design](https://iconify.design) at compile time. The SVGs you use are embedded in your binary as `&'static str`. About 470,000 icons from 276 icon sets are available.

## Setup

Enable each icon set you use as a feature:

```toml
[dependencies]
aurora_iconify = { version = "0.4", features = ["mage", "lucide"] }
```

Set features use the Iconify prefix, such as `material-symbols`. The full list is in the [`aurora_iconify` features](https://github.com/drew-chase/aurora-ui/blob/master/crates/aurora_iconify/Cargo.toml).

## `icon_sets!`

Declare which sets to use. Every enabled set has accessors for all its icons, and only the icons your crate refers to are embedded:

```rust
aurora_iconify::icon_sets!("mage", "lucide");

let svg: &str = Icon::mage().calendar_2_fill();
let svg: Option<&str> = Icon::mage().by_name("calendar-2-fill");
let svg: Option<&str> = Icon::from_set("mage").and_then(|s| s.by_name("calendar-2-fill"));
```

`icon_sets!` generates:

- `Icon`, with one function per declared set (`Icon::mage()`) and `Icon::from_set(name)`
- `Provider`, the type that gives the accessors the embedded icon data
- Per-set accessors with one method per icon (`MageIcons::calendar_2_fill()`) and `by_name`

A declared set must also be enabled as a feature. If it is not, the build fails with a message naming the feature to add.

Each set can also say what else to embed:

```rust
aurora_iconify::icon_sets!(
    "mage",                         // the icons this crate refers to
    "lucide": ["arrow-left", "x"],  // ...plus these, always
    "tabler": all,                  // every icon in the set
);
```

## Icon names

Each icon becomes a method. Names are sanitized: hyphens become underscores, names that start with a digit get a `_` prefix, and Rust keywords get an `_icon` suffix.

| Icon name | Rust method |
|---|---|
| `calendar-2-fill` | `calendar_2_fill()` |
| `arrow-left` | `arrow_left()` |
| `3d-rotate` | `_3d_rotate()` |
| `box` | `box_icon()` |

If two names sanitize to the same method, the first one gets the method, and the other is still reachable through `by_name`.

## Dynamic access

```rust
// By name within a set. Use the original name, with hyphens.
let svg: Option<&str> = Icon::mage().by_name("calendar-2-fill");

// By set name and icon name. `None` if the set is not declared in `icon_sets!`.
let svg = Icon::from_set("mage").and_then(|set| set.by_name("calendar-2-fill"));
```

`by_name` finds only embedded icons: those called by method, those whose name appears in a string literal in your crate, and those listed in `icon_sets!`. For a name known only at run time, list the candidates or embed the set:

```rust
aurora_iconify::icon_sets!("lucide": ["arrow-left", "arrow-right"]);

let svg = Icon::lucide().by_name(&format!("arrow-{direction}"));
```

## Which icons get embedded

The macro reads the source text of the crate that calls it and embeds every icon whose name or method name appears there. This includes some icons you don't use, such as a variable called `search` embedding the `search` icon. That's deliberate: it errs on the side of inclusion.

The scan cannot see a reference when:

- another crate calls an accessor re-exported from it. Only the crate that calls `icon_sets!` is scanned.
- the method name is assembled by a macro, such as `paste!`.
- the code lives outside the package directory (`#[path = "../shared.rs"]`) or in a non-`.rs` file pulled in with `include!`.

In those cases, list the icons or use `"set": all`. Calling an accessor whose icon was not embedded panics with the caller's location and a message naming the icon and the fix.

## Hover previews and build time

Each icon method has hover documentation showing its preview. Turn it off with `default-features = false` and then list the sets again if you need faster builds:

```toml
aurora_iconify = { version = "0.4", default-features = false, features = ["lucide"] }
```

Enabling a set compiles its accessors once, in the `aurora_iconify` crate, and not in every crate that uses icons.

## Caching

Downloads are cached in `target/.iconify-cache/v3` (override with the `ICONIFY_CACHE_DIR` environment variable):

- Each downloaded icon is kept until the cache is deleted. `cargo clean` removes it.
- Icon names are not downloaded. They are bundled with the crate.

A build needs network access only for an icon that has not been downloaded before. If that download fails, the build fails for icons your code clearly asks for (`.icon_name()` calls, quoted names, the explicit list). A word that only coincides with an icon name is skipped.

Set `ICONIFY_API_URL` to use a self-hosted Iconify API.

## Updating icon names

The icon names are a snapshot. An icon added upstream after a release becomes available with the next release. Maintainers refresh the snapshot with `just iconify-catalog` (needs network access).

## Upgrading

### From 0.3

Enable the sets you use as features. The call sites don't change.

```toml
aurora_iconify = { version = "0.4", features = ["lucide"] }
```

Other changes:

- **Generic accessor types.** `LucideIcons` is now `LucideIcons<P>`, and `DynIconSet` is `DynIconSet<P>`. Code that only calls methods on `Icon` doesn't change. Code that names these types needs a type alias, with `Provider` being the type `icon_sets!` generates in the module that calls it:

  ```rust,ignore
  type Lucide = aurora_iconify::LucideIcons<crate::aurora::Provider>;
  ```

- **Bundled icon names.** `icon_sets!` no longer downloads icon name lists.
- **`"set": all` skips missing icons.** If the API no longer serves an icon, it is left out and its accessor panics at run time. Previously the build failed.
- **Cache location.** The cache moved to `target/.iconify-cache/v3`. The old `v2` directory can be deleted.

### From 0.1.x

0.1.x embedded every icon of every listed set. Since 0.3, only the icons your crate refers to are embedded, unless you ask for `"set": all`. If you look up icons with `by_name` using names that never appear in your source, add `: all` (or a list of names) to those sets. Then follow the 0.3 steps above.

## Example

```rust
aurora_iconify::icon_sets!("mage");

fn main() {
    // Type-safe access
    let svg = Icon::mage().calendar_2_fill();
    println!("SVG length: {} bytes", svg.len());

    // Dynamic access
    println!("Found: {}", Icon::mage().by_name("chart-fill").is_some());

    // Dynamic set + name
    let svg = Icon::from_set("mage").and_then(|set| set.by_name("calendar-2-fill"));
    println!("Found: {}", svg.is_some());
}
```
