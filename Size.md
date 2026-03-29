# Size

The `Size` struct represents 2D dimensions with `width` and `height`. It lives in the `aurora_core::geometry::size` module.

## Struct

```rust
pub struct Size {
    pub width: f32,
    pub height: f32,
}
```

## Constructors

### `Size::new(width, height)`

Creates a size from the given dimensions.

### `Size::zero()`

Returns a zero-sized `Size` (0 x 0).

## Methods

### `is_zero() -> bool`

Returns `true` if both dimensions are zero.

### `contains(&self, other: &Size) -> bool`

Returns `true` if this size can fully contain `other` (both width and height are greater than or equal).

```rust
# use aurora_core::geometry::size::Size;
let outer = Size::new(100.0, 100.0);
let inner = Size::new(50.0, 50.0);
assert!(outer.contains(&inner));
```

### `area() -> f32`

Returns the area (`width * height`).

```rust
# use aurora_core::geometry::size::Size;
let size = Size::new(800.0, 600.0);
assert_eq!(size.area(), 480_000.0);
```

### `is_valid() -> bool`

Returns `true` if both dimensions are positive (greater than zero).

### `is_square() -> bool`

Returns `true` if `width` equals `height`.

## Traits

### `From<(f32, f32)>`

Converts a tuple into a `Size`.

```rust
# use aurora_core::geometry::size::Size;
let size: Size = (800.0, 600.0).into();
```
