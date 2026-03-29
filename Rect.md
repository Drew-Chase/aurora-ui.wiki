# Rect

The `Rect` struct represents an axis-aligned rectangle defined by two corner points. It lives in the `aurora_core::geometry::rect` module.

`(x1, y1)` is the top-left corner and `(x2, y2)` is the bottom-right corner. A valid rect satisfies `x1 <= x2` and `y1 <= y2`.

## Struct

```rust
pub struct Rect {
    pub x1: f32,
    pub y1: f32,
    pub x2: f32,
    pub y2: f32,
}
```

## Constructors

### `Rect::new(x1, y1, x2, y2)`

Creates a rectangle from explicit corner coordinates.

### `Rect::from_origin_size(point, size)`

Creates a rectangle from a `Point` origin and a `Size`.

```rust
# use aurora_core::geometry::rect::Rect;
# use aurora_core::geometry::point::Point;
# use aurora_core::geometry::size::Size;
let rect = Rect::from_origin_size(Point::new(10.0, 20.0), Size::new(100.0, 50.0));
// x1: 10, y1: 20, x2: 110, y2: 70
```

### `Rect::from_size(size)`

Creates a rectangle at the origin `(0, 0)` with the given size.

### `Rect::zero()`

Returns a zero-sized rectangle at the origin.

## Methods

### Dimensions

#### `width() -> f32`

Returns the width (`x2 - x1`).

#### `height() -> f32`

Returns the height (`y2 - y1`).

#### `size() -> Size`

Returns the size of the rectangle as a `Size`.

#### `center() -> Point`

Returns the center point.

### Inset / Outset

These methods come in two variants: immutable (returns new `Rect`) and mutable (modifies in place).

#### `inset(edges)` / `inset_mut(edges)`

Shrinks the rectangle inward by the given `Edges`. The result is clamped so that `x2 >= x1` and `y2 >= y1`.

```rust
# use aurora_core::geometry::rect::Rect;
# use aurora_core::geometry::edges::Edges;
let rect = Rect::new(0.0, 0.0, 100.0, 100.0);
let edges = Edges::all(10.0);
let inset = rect.inset(&edges);
// x1: 10, y1: 10, x2: 90, y2: 90
```

#### `outset(edges)` / `outset_mut(edges)`

Expands the rectangle outward by the given `Edges`.

### Positioning

#### `set_origin(point)` / `set_origin_mut(point)`

Repositions the rectangle to the given origin, preserving its size.

#### `translate(point)` / `translate_mut(point)`

Offsets the rectangle by the given point.

```rust
# use aurora_core::geometry::rect::Rect;
# use aurora_core::geometry::point::Point;
let rect = Rect::new(10.0, 10.0, 50.0, 50.0);
let moved = rect.translate(&Point::new(5.0, -5.0));
// x1: 15, y1: 5, x2: 55, y2: 45
```

### Hit Testing & Spatial Queries

#### `contains(point) -> bool`

Returns `true` if the point lies within the rectangle (inclusive bounds).

#### `intersects(other) -> bool`

Returns `true` if this rectangle overlaps with `other`.

#### `intersection(other) -> Option<Rect>`

Returns the overlapping region, or `None` if the rectangles don't overlap.

#### `union(other) -> Rect`

Returns the smallest rectangle that contains both `self` and `other`.

### Predicates

#### `is_valid() -> bool`

Returns `true` if `x1 <= x2` and `y1 <= y2`.

#### `is_zero() -> bool`

Returns `true` if all coordinates are zero.

#### `is_square() -> bool`

Returns `true` if width equals height.

#### `is_uniform() -> bool`

Returns `true` if all four coordinates are equal.

## Traits

### `Add<Size>` / `AddAssign<Size>`

Extends the rectangle's bottom-right corner by the given size.

```rust
# use aurora_core::geometry::rect::Rect;
# use aurora_core::geometry::size::Size;
let rect = Rect::new(0.0, 0.0, 50.0, 50.0);
let bigger = rect + Size::new(10.0, 20.0);
// x1: 0, y1: 0, x2: 60, y2: 70
```

### `From<(f32, f32, f32, f32)>`

Converts a tuple into a `Rect`.

```rust
# use aurora_core::geometry::rect::Rect;
let rect: Rect = (0.0, 0.0, 100.0, 50.0).into();
```
