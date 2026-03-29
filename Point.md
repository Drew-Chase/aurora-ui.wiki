# Point

The `Point` struct represents a 2D position with `x` and `y` coordinates. It lives in the `aurora_core::geometry::point` module.

## Struct

```rust
pub struct Point {
	pub x: f32,
	pub y: f32,
}
```

## Constructors

### `Point::new(x, y)`

Creates a point from the given coordinates.

```rust
# use aurora_core::geometry::point::Point;
let p = Point::new(10.0, 20.0);
```

## Traits

### Arithmetic Operators

`Point` supports `Add`, `AddAssign`, `Sub`, and `SubAssign` with multiple right-hand types:

| Operation        | RHS Type     | Result                                |
|------------------|--------------|---------------------------------------|
| `point + point`  | `Point`      | Component-wise addition               |
| `point + scalar` | `f32`        | Adds scalar to both components        |
| `point + tuple`  | `(f32, f32)` | Adds `(dx, dy)` to the point          |
| `point - point`  | `Point`      | Component-wise subtraction            |
| `point - scalar` | `f32`        | Subtracts scalar from both components |
| `point - tuple`  | `(f32, f32)` | Subtracts `(dx, dy)` from the point   |

`AddAssign` is available for `f32` and `(f32, f32)`. `SubAssign` is available for `f32`.

```rust
# use aurora_core::geometry::point::Point;
let a = Point::new(10.0, 20.0);
let b = Point::new(5.0, 5.0);

let c = a + b;          // Point { x: 15.0, y: 25.0 }
let d = a - 3.0;        // Point { x: 7.0, y: 17.0 }
let e = a + (1.0, 2.0); // Point { x: 11.0, y: 22.0 }
```

### `From<(f32, f32)>`

Converts a tuple into a `Point`.

```rust
# use aurora_core::geometry::point::Point;
let p: Point = (10.0, 20.0).into();
```
