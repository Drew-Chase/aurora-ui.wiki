# ColorPicker

A color selection widget with a saturation/brightness gradient area, horizontal hue slider, preview swatch, hex/RGB display, and optional preset palette.

## Quick start

```rust
use aurora_widgets::components::color_picker::ColorPicker;

ColorPicker::new()
    .hue(210.0)
    .saturation(0.8)
    .brightness(0.9)
    .width(320.0)
    .on_change(|color| println!("Selected: {color}"))
```

## API

| Method | Description |
|--------|-------------|
| `hue(f32)` | Hue angle in degrees (0.0..360.0) |
| `saturation(f32)` | Saturation (0.0..1.0) |
| `brightness(f32)` | Value/brightness (0.0..1.0) |
| `color(Color)` | Set from an existing RGB color (converts to HSV internally) |
| `show_hex(bool)` | Show hex string display (default: true) |
| `show_rgb(bool)` | Show RGB value display (default: true) |
| `palette(Vec<Color>)` | Preset color swatches shown in a grid |
| `width(f32)` | Explicit width; fills available space if omitted |
| `sv_area_height(f32)` | Height of the SV gradient area (default: 180.0) |
| `hue_bar_height(f32)` | Height of the hue slider bar (default: 20.0) |
| `swatch_size(f32)` | Size of each palette swatch (default: 24.0) |
| `background(Color)` | Background color of the widget |
| `border_color(Color)` | Border color |
| `corners(Corners)` | Corner radii (default: 8.0) |
| `on_change(FnMut(Color))` | Fires when the selected color changes |
| `selected_color() -> Color` | Returns the currently selected color |

## Layout

The widget is composed of vertically stacked sections:

1. **Saturation/Brightness area** -- a 2D gradient where the X axis is saturation (left=0, right=1) and the Y axis is brightness (top=1, bottom=0). A crosshair indicator shows the current position.
2. **Hue slider** -- a horizontal bar showing the full hue spectrum (0-360 degrees). A vertical indicator marks the current hue.
3. **Info row** -- a preview swatch (32x32) alongside hex (`#RRGGBB`) and RGB (`R: 255  G: 128  B: 0`) text.
4. **Palette** (optional) -- a row of clickable color swatches.

## Interaction

- **Click/drag in SV area**: updates saturation and brightness, fires `on_change`.
- **Click/drag on hue bar**: updates hue, fires `on_change`.
- **Click on palette swatch**: sets color from preset, fires `on_change`.
- Cursor changes to crosshair over the SV area and pointer over the hue bar and palette.

## Color conversion

The widget stores color in HSV (hue, saturation, value) internally and converts to/from RGB for display and callbacks. Helper functions `hsv_to_rgb` and `rgb_to_hsv` handle the conversion.

## With preset palette

```rust
ColorPicker::new()
    .hue(0.0)
    .saturation(1.0)
    .brightness(1.0)
    .width(320.0)
    .palette(vec![
        Color::from_hex(0xef4444, false),
        Color::from_hex(0xf97316, false),
        Color::from_hex(0xeab308, false),
        Color::from_hex(0x22c55e, false),
        Color::from_hex(0x3b82f6, false),
        Color::from_hex(0x8b5cf6, false),
        Color::from_hex(0xec4899, false),
    ])
```

## Initialize from RGB

```rust
ColorPicker::new()
    .color(Color::from_hex(0x22c55e, false))
    .width(320.0)
```
