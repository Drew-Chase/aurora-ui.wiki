# Fonts

The `aurora_fonts` crate fetches font families from [Google Fonts](https://fonts.google.com) at compile time and embeds the `.ttf` bytes directly in your binary. Over 1,600 font families are available with zero runtime cost.

## Setup

```toml
[dependencies]
aurora_fonts = { path = "crates/aurora_fonts" }
```

## `font_families!` Macro

Declares which font families to include. Family names are **case-insensitive**.

```rust,ignore
aurora_fonts::font_families!("Roboto", "Open Sans");
```

This generates:

- `FontFamily` struct with one method per family
- Per-family structs with named weight methods
- `.weight(n)` / `.weight_italic(n)` for numeric access
- `FontFamily::by_name(name)` for dynamic selection

## Named Weight Methods

Each available weight gets a named method returning `&'static [u8]` (raw `.ttf` bytes):

```rust,ignore
aurora_fonts::font_families!("Roboto");

let regular: &[u8] = FontFamily::roboto().regular();
let bold: &[u8] = FontFamily::roboto().bold();
let italic: &[u8] = FontFamily::roboto().italic();
let bold_italic: &[u8] = FontFamily::roboto().bold_italic();
let thin: &[u8] = FontFamily::roboto().thin();
```

### Weight mapping

| Weight | Normal | Italic |
|--------|--------|--------|
| 100 | `thin()` | `thin_italic()` |
| 200 | `extra_light()` | `extra_light_italic()` |
| 300 | `light()` | `light_italic()` |
| 400 | `regular()` | `italic()` |
| 500 | `medium()` | `medium_italic()` |
| 600 | `semi_bold()` | `semi_bold_italic()` |
| 700 | `bold()` | `bold_italic()` |
| 800 | `extra_bold()` | `extra_bold_italic()` |
| 900 | `black()` | `black_italic()` |

Only methods for weights the font actually provides are generated.

## Numeric Weight Access

```rust,ignore
// Single weight:
let font: Option<&[u8]> = FontFamily::roboto().weight(500);
let font: Option<&[u8]> = FontFamily::roboto().weight_italic(700);

// Multiple weights (skips unavailable):
let fonts: Vec<&[u8]> = FontFamily::roboto().with_weights(&[100, 400, 700]);
```

## Dynamic Family Access

```rust,ignore
let font = FontFamily::by_name("roboto")
    .and_then(|f| f.weight(400));
```

`by_name()` is case-insensitive and returns `Option<DynFontFamily>`.

## Using with AuroraUI

The bytes returned are raw `.ttf` files, compatible with `App::font()` and `FontManager::load_from_bytes()`:

```rust,ignore
aurora_fonts::font_families!("Roboto");

App::new()
    .font(FontFamily::roboto().regular())
    .font(FontFamily::roboto().bold())
    .run(|window, _frame| { /* ... */ })
```

## Caching

Font files are cached in `target/.fonts-cache/` relative to your project root:

- **Metadata catalog**: cached as `metadata.json`, expires after 30 days
- **Font files**: cached as `{family}/{weight}.ttf`, expires after 30 days
- If the API is unreachable and a cache exists, the stale cache is used

## Example

```rust,ignore
aurora_fonts::font_families!("Roboto");

fn main() {
    let regular = FontFamily::roboto().regular();
    println!("Roboto Regular: {} bytes", regular.len());

    let bold = FontFamily::roboto().bold();
    println!("Roboto Bold: {} bytes", bold.len());

    let fonts = FontFamily::roboto().with_weights(&[100, 400, 700]);
    println!("Loaded {} weights", fonts.len());
}
```
