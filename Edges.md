# Edges

The `Edges` struct represents edge insets (top, right, bottom, left) describing spacing around a rectangle. It lives in the `aurora_core::geometry::edges` module. Commonly used for padding, margins, or border widths.

## Struct

```rust
pub struct Edges {
	pub top: f32,
	pub right: f32,
	pub bottom: f32,
	pub left: f32,
}
```

## Constructors

### `Edges::new(top, right, bottom, left)`

Creates edges from individual values in CSS order.

### `Edges::zero()`

Returns edges where all sides are zero.

### `Edges::all(value)`

Returns edges where all four sides share the same value.

```rust
# use aurora_core::geometry::edges::Edges;
let padding = Edges::all(10.0);
```

### `Edges::symmetric(horizontal, vertical)`

Returns edges with symmetric horizontal and vertical values. `horizontal` is applied to left and right; `vertical` is applied to top and bottom.

```rust
# use aurora_core::geometry::edges::Edges;
let margin = Edges::symmetric(8.0, 16.0);
assert_eq!(margin.left, 8.0);
assert_eq!(margin.top, 16.0);
```

### `Edges::xy(x, y)`

Alias for [`symmetric`](#edgessymmetrichorizontal-vertical).

## Methods

### `size() -> Size`

Returns the total size occupied by these edges as a `Size`. Width is `left + right`, height is `top + bottom`.

### `horizontal() -> f32`

Returns the combined left and right edge widths.

### `vertical() -> f32`

Returns the combined top and bottom edge widths.

```rust
# use aurora_core::geometry::edges::Edges;
let edges = Edges::new(10.0, 20.0, 30.0, 40.0);
assert_eq!(edges.horizontal(), 60.0); // left + right
assert_eq!(edges.vertical(), 40.0);   // top + bottom
```

### `is_uniform() -> bool`

Returns `true` if the horizontal pair and vertical pair are each equal (`top == bottom` and `left == right`).

### `is_zero() -> bool`

Returns `true` if all edges are zero.

## Logical Properties (i18n / RTL)

These methods resolve physical edges based on the current text direction (`TextDirection::Ltr` or `TextDirection::Rtl`). Use them to write direction-agnostic layout code.

### `inline_start(direction) -> f32`

Returns the inline-start edge: `left` in LTR, `right` in RTL.

### `inline_end(direction) -> f32`

Returns the inline-end edge: `right` in LTR, `left` in RTL.

### `block_start() -> f32`

Returns the block-start edge (always `top` in horizontal writing modes).

### `block_end() -> f32`

Returns the block-end edge (always `bottom` in horizontal writing modes).

### `resolve(direction) -> Edges`

Returns a copy with `left` and `right` swapped when direction is RTL. LTR returns the edges unchanged.

```rust
# use aurora_core::geometry::edges::Edges;
# use aurora_core::direction::TextDirection;
let padding = Edges::new(10.0, 20.0, 10.0, 40.0);
let rtl = padding.resolve(TextDirection::Rtl);
assert_eq!(rtl.left, 20.0);  // was right
assert_eq!(rtl.right, 40.0); // was left
```

### `Edges::logical(block_start, inline_end, block_end, inline_start, direction)`

Creates edges from logical values, resolving them to physical left/right based on direction.

```rust
# use aurora_core::geometry::edges::Edges;
# use aurora_core::direction::TextDirection;
let padding = Edges::logical(10.0, 20.0, 10.0, 40.0, TextDirection::Rtl);
assert_eq!(padding.left, 20.0);   // inline_end in RTL
assert_eq!(padding.right, 40.0);  // inline_start in RTL
```

## Traits

### `From<f32>`

Converts a scalar into uniform edges (all sides equal).

```rust
# use aurora_core::geometry::edges::Edges;
let edges: Edges = 10.0.into(); // all sides 10.0
```
