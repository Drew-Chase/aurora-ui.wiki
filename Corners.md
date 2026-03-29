# Corners

The `Corners` struct stores independent corner radii for a rounded rectangle. It lives in the `aurora_core::geometry::corners` module. Field order follows CSS: top-left, top-right, bottom-right, bottom-left.

## Struct

```rust
pub struct Corners {
	pub top_left: f32,
	pub top_right: f32,
	pub bottom_right: f32,
	pub bottom_left: f32,
}
```

## Constructors

### `Corners::new(top_left, top_right, bottom_right, bottom_left)`

Creates corners from individual radii.

### `Corners::all(radius)`

Returns corners where all four radii share the same value.

```rust
# use aurora_core::geometry::corners::Corners;
let corners = Corners::all(8.0);
```

### `Corners::zero()`

Returns corners with all radii set to zero.

### `Corners::square()`

Alias for `zero()`. Returns corners with no rounding.

### `Corners::from_array(array)`

Creates corners from a `&[f32; 4]` in order `[top_left, top_right, bottom_right, bottom_left]`.

## Methods

Most methods come in two variants:

- **Immutable** (e.g. `top`) — takes `&self`, returns a new `Corners`.
- **Mutable** (e.g. `top_mut`) — takes `&mut self`, modifies in place, returns `&mut Self` for chaining.

### `top(radius)` / `top_mut(radius)`

Sets both top-left and top-right radii.

```rust
# use aurora_core::geometry::corners::Corners;
let c = Corners::zero().top(12.0);
// top_left: 12.0, top_right: 12.0, bottom_right: 0.0, bottom_left: 0.0
```

### `bottom(radius)` / `bottom_mut(radius)`

Sets both bottom-left and bottom-right radii.

### `left(radius)` / `left_mut(radius)`

Sets both top-left and bottom-left radii.

### `right(radius)` / `right_mut(radius)`

Sets both top-right and bottom-right radii.

### `set(radius)` / `set_mut(radius)`

Sets all four radii.

### Chaining mutable calls

```rust
# use aurora_core::geometry::corners::Corners;
let mut c = Corners::zero();
c.top_mut(8.0).left_mut(4.0);
```

### `is_square() -> bool`

Returns `true` if all corners have zero radius.

### `to_array() -> [f32; 4]`

Converts the corners to `[top_left, top_right, bottom_right, bottom_left]`.

### `is_uniform() -> bool`

Returns `true` if all four radii are equal.

### `is_zero() -> bool`

Returns `true` if all radii are zero.

## Traits

### `From<f32>`

Converts a scalar into uniform corners.

```rust
# use aurora_core::geometry::corners::Corners;
let corners: Corners = 8.0.into();
```
