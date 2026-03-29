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

## Constants

Named color constants for common values:

| Constant | Value |
|---|---|
| `Color::BLACK` | `(0, 0, 0, 255)` |
| `Color::WHITE` | `(255, 255, 255, 255)` |
| `Color::RED` | `(255, 0, 0, 255)` |
| `Color::GREEN` | `(0, 255, 0, 255)` |
| `Color::BLUE` | `(0, 0, 255, 255)` |
| `Color::TRANSPARENT` | `(0, 0, 0, 0)` |

## Constructors

### `Color::new(red, green, blue, alpha)`

Creates a color from individual RGBA channel values (0–255). This is a `const fn`, so it can be used in constant expressions.

### `Color::from_rgb(red, green, blue)`

Creates a fully opaque color from RGB values. Alpha is set to 255.

### `Color::from_rgba(red, green, blue, alpha)`

Creates a color from RGBA values.

### `Color::from_hex(hex, has_alpha)`

Creates a color from a hex integer. When `has_alpha` is `true`, the value is interpreted as RGBA (`0xRRGGBBAA`); otherwise as RGB (`0xRRGGBB`) with alpha defaulting to 255.

```rust
# use aurora_core::color::Color;
let color = Color::from_hex(0xff00ff, false);       // magenta, fully opaque
let color = Color::from_hex(0xff00ff80, true);       // magenta, 50% transparent
```

### `Color::from_hsl(hue, saturation, lightness)`

Creates a fully opaque color from HSL values. A convenience wrapper around `from_hsla` with alpha set to 1.0.

- **hue** — degrees on the color wheel (0–360, wraps via modulo).
- **saturation** — 0.0 (grey) to 1.0 (full color), clamped.
- **lightness** — 0.0 (black) to 1.0 (white), clamped.

```rust
# use aurora_core::color::Color;
let red = Color::from_hsl(0, 1.0f32, 0.5f32);
let green = Color::from_hsl(120, 1.0f32, 0.5f32);
```

### `Color::from_hsla(hue, saturation, lightness, alpha)`

Creates a color from HSLA values. Same as `from_hsl` but with an alpha parameter (0.0–1.0).

```rust
# use aurora_core::color::Color;
let semi_transparent_blue = Color::from_hsla(240, 1.0f32, 0.5f32, 0.5f32);
```

## Methods

### `to_hex() -> u64`

Converts the color to a hex integer in RGBA format (`0xRRGGBBAA`).

```rust
# use aurora_core::color::Color;
let color = Color::from_rgb(255, 0, 255);
assert_eq!(color.to_hex(), 0xff00ffff);
```

### `to_rgb_u32() -> u32`

Packs the color into a `u32` in `0x00RRGGBB` format. Alpha is discarded. This is the format expected by softbuffer.

```rust
# use aurora_core::color::Color;
let color = Color::from_rgb(255, 128, 0);
assert_eq!(color.to_rgb_u32(), 0x00FF8000);
```

### `to_argb_u32() -> u32`

Packs the color into a `u32` in `0xAARRGGBB` format. Common in Direct2D, GDI+, and Windows-native APIs.

```rust
# use aurora_core::color::Color;
let color = Color::from_rgba(255, 128, 0, 200);
assert_eq!(color.to_argb_u32(), 0xC8FF8000);
```

### `to_abgr_u32() -> u32`

Packs the color into a `u32` in `0xAABBGGRR` format. Common in OpenGL, Vulkan, and other GPU APIs that expect little-endian RGBA byte order.

```rust
# use aurora_core::color::Color;
let color = Color::from_rgb(255, 0, 0);
assert_eq!(color.to_argb_u32(), 0xFFFF0000); // ARGB: red in bits 16–23
assert_eq!(color.to_abgr_u32(), 0xFF0000FF); // ABGR: red in bits 0–7
```

### `to_array() -> [f32; 4]`

Converts the color to a normalized `[r, g, b, a]` array with values in 0.0–1.0.

```rust
# use aurora_core::color::Color;
let color = Color::from_rgba(255, 128, 0, 255);
let arr = color.to_array(); // [1.0, 0.502, 0.0, 1.0]
```

### `lerp(&self, other, time) -> Color`

Linearly interpolates between two colors. `time` is clamped to 0.0–1.0.

```rust
# use aurora_core::color::Color;
let black = Color::from_rgb(0, 0, 0);
let white = Color::from_rgb(255, 255, 255);
let grey = black.lerp(&white, 0.5); // (128, 128, 128)
```

### `Color::lerp_many(colors, time) -> Color`

Interpolates across a sequence of colors. `time` (0.0–1.0) is distributed evenly across adjacent color pairs.

```rust
# use aurora_core::color::Color;
let red = Color::from_rgb(255, 0, 0);
let green = Color::from_rgb(0, 255, 0);
let blue = Color::from_rgb(0, 0, 255);

let color = Color::lerp_many(&[red, green, blue], 0.5); // green
let color = Color::lerp_many(&[red, green, blue], 0.25); // between red and green
```

## Traits

### `Display`

Formats the color as a CSS-style `#rrggbbaa` hex string.

```rust
# use aurora_core::color::Color;
let color = Color::from_hex(0xff00ff, false);
assert_eq!(format!("{}", color), "#ff00ffff");
```

### `IntoColor`

A trait for converting hex strings (without a leading `#`) into `Color` values. Implemented for both `String` and `&str`. The `has_alpha` parameter controls whether the string is parsed as RGBA or RGB.

Returns black (`#000000`) if the string is not valid hex.

```rust
use aurora_core::color::IntoColor;

let color = "ff00ff".color(false);              // &str, RGB
let color = "00ff0080".to_string().color(true); // String, RGBA
```

## Macros

Shorthand macros are available for each constructor:

| Macro               | Equivalent                     |
|---------------------|--------------------------------|
| `rgb!(r, g, b)`     | `Color::from_rgb(r, g, b)`     |
| `rgba!(r, g, b, a)` | `Color::from_rgba(r, g, b, a)` |
| `hsl!(h, s, l)`     | `Color::from_hsl(h, s, l)`     |
| `hsla!(h, s, l, a)` | `Color::from_hsla(h, s, l, a)` |
| `lerp!(t, c1, c2, ...)` | `Color::lerp_many(&[c1, c2, ...], t)` |

```rust
use aurora_core::color::Color;
use aurora_core::{rgb, rgba, hsl, hsla, lerp};

let magenta = rgb!(255, 0, 255);
let semi = rgba!(255, 0, 255, 128);
let red = hsl!(0, 1.0f32, 0.5f32);
let faded = hsla!(120, 1.0f32, 0.5f32, 0.5f32);
```

The `lerp!` macro accepts any number of colors and a time value:

```rust
use aurora_core::color::{Color, IntoColor};
use aurora_core::lerp;

let color1 = "ff00ff".color(false);
let color2 = "cc00ff".color(false);
let color3 = "08ff00".color(false);
let color4 = "000000".color(false);

let blended = lerp!(0.5, color1, color2, color3, color4);
```
