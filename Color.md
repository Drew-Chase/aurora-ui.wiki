# Color

The `Color` struct represents an RGBA color with 8-bit channels. It lives in the `aurora_core::color` module.

## Struct

```rust
pub struct Color {
	pub red: u8,
	pub green: u8,
	pub blue: u8,
	pub alpha: u8,
}
```

## Constructors

### `Color::new(red, green, blue, alpha)`

Creates a color from individual RGBA channel values (0–255).

### `Color::from_rgb(red, green, blue)`

Creates a fully opaque color from RGB values. Alpha is set to 255.

### `Color::from_rgba(red, green, blue, alpha)`

Creates a color from RGBA values.

### `Color::from_hex(hex)`

Creates a color from a hex integer. Values greater than `0xFFFFFF` are interpreted as RGBA (`0xRRGGBBAA`); otherwise as RGB (`0xRRGGBB`) with alpha defaulting to 255.

```rust
let color = Color::from_hex(0xff00ff);       // magenta, fully opaque
let color = Color::from_hex(0xff00ff80);     // magenta, 50% transparent
```

### `Color::from_hsl(hue, saturation, lightness)`

Creates a fully opaque color from HSL values. A convenience wrapper around `from_hsla` with alpha set to 1.0.

- **hue** — degrees on the color wheel (0–360, wraps via modulo).
- **saturation** — 0.0 (grey) to 1.0 (full color), clamped.
- **lightness** — 0.0 (black) to 1.0 (white), clamped.

```rust
let red = Color::from_hsl(0, 1.0f32, 0.5f32);
let green = Color::from_hsl(120, 1.0f32, 0.5f32);
```

### `Color::from_hsla(hue, saturation, lightness, alpha)`

Creates a color from HSLA values. Same as `from_hsl` but with an alpha parameter (0.0–1.0).

```rust
let semi_transparent_blue = Color::from_hsla(240, 1.0f32, 0.5f32, 0.5f32);
```

## Methods

### `to_hex() -> u64`

Converts the color to a hex integer in RGBA format (`0xRRGGBBAA`).

```rust
let color = Color::from_rgb(255, 0, 255);
assert_eq!(color.to_hex(), 0xff00ffff);
```

## Traits

### `Display`

Formats the color as a CSS-style `#rrggbb` hex string. Alpha is not included in the output.

```rust
let color = Color::from_hex(0xff00ff);
assert_eq!(format!("{}", color), "#ff00ff");
```

### `StringColor`

A trait for converting hex strings (without a leading `#`) into `Color` values. Implemented for both `String` and `&str`.

Returns black (`#000000`) if the string is not valid hex.

```rust
use aurora_core::color::StringColor;

let color = "ff00ff".color();       // &str
let color = "00ff00".to_string().color();  // String
```

## Macros

Shorthand macros are available for each constructor:

| Macro               | Equivalent                     |
|---------------------|--------------------------------|
| `rgb!(r, g, b)`     | `Color::from_rgb(r, g, b)`     |
| `rgba!(r, g, b, a)` | `Color::from_rgba(r, g, b, a)` |
| `hsl!(h, s, l)`     | `Color::from_hsl(h, s, l)`     |
| `hsla!(h, s, l, a)` | `Color::from_hsla(h, s, l, a)` |

```rust
use aurora_core::color::Color;
use aurora_core::{rgb, rgba, hsl, hsla};

let magenta = rgb!(255, 0, 255);
let semi = rgba!(255, 0, 255, 128);
let red = hsl!(0, 1.0f32, 0.5f32);
let faded = hsla!(120, 1.0f32, 0.5f32, 0.5f32);
```
