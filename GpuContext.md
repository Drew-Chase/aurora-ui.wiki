# GpuContext

The `GpuContext` trait defines the GPU surface abstraction used by AuroraUI's rendering pipeline. It lives in the `aurora_gpu::gpu_context` module.

Backends implement this trait behind feature flags. The trait provides a retained pixel buffer that persists between frames — drawing writes to the buffer via `buffer_mut()`, then `present()` copies to the surface.

## Trait

```rust
pub trait GpuContext {
    fn resize(&mut self, width: u32, height: u32);
    fn size(&self) -> (u32, u32);
    fn clear(&mut self, color: Color);
    fn buffer_mut(&mut self) -> &mut [u32];
    fn present(&mut self);
}
```

## Methods

### `resize(width, height)`

Resizes the internal buffer and surface to the given physical pixel dimensions. Called on window resize events. Implementations should no-op when width or height is zero.

### `size() -> (u32, u32)`

Returns the current buffer dimensions as `(width, height)` in physical pixels.

### `clear(color)`

Fills the entire buffer with the given color. Uses `Color::to_rgb_u32()` for the softbuffer backend.

### `buffer_mut() -> &mut [u32]`

Returns a mutable reference to the raw pixel buffer. Each `u32` is a pixel in `0x00RRGGBB` format. The buffer is laid out row-major: pixel at `(x, y)` is at index `y * width + x`.

This is the primary entry point for drawing — the `Canvas` abstraction in `aurora_render` wraps this buffer.

### `present()`

Copies the internal buffer to the display surface and flips. One memcpy per frame.

## Backends

### `SoftbufferBackend` (feature: `software`)

CPU software rendering via the `softbuffer` crate. Smallest binary size, no GPU driver dependency. Uses a `Vec<u32>` as the retained pixel buffer.

```rust
use aurora_gpu::backend::softbuffer::SoftbufferBackend;

let backend = SoftbufferBackend::new(window)?;
```

#### Construction

`SoftbufferBackend::new(window)` takes an `Arc<winit::window::Window>` and returns `Result<Self, SoftBufferError>`. The buffer starts empty — call `resize()` before drawing.
