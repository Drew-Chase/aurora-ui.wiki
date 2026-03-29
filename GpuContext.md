# GpuContext

The `GpuContext` trait defines the GPU surface abstraction used by AuroraUI's rendering pipeline. It lives in the `aurora_gpu::gpu_context` module.

Backends implement this trait behind feature flags. The trait provides a retained pixel buffer that persists between frames — drawing writes to the buffer via `buffer_mut()`, then `present()` copies to the surface.

## Trait

```rust,ignore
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

Fills the entire buffer with the given color. Uses `Color::to_rgb_u32()` internally.

### `buffer_mut() -> &mut [u32]`

Returns a mutable reference to the raw pixel buffer. Each `u32` is a pixel in `0x00RRGGBB` format. The buffer is laid out row-major: pixel at `(x, y)` is at index `y * width + x`.

This is the primary entry point for drawing — the `Canvas` abstraction in `aurora_render` wraps this buffer.

### `present()`

Copies the internal buffer to the display surface and presents the frame. The mechanism depends on the backend.

## Backends

All backends implement the same `GpuContext` trait. Swap backends by changing the feature flag — no code changes needed.

### `SoftbufferBackend` (feature: `software`)

CPU software rendering via the `softbuffer` crate. Smallest binary size, no GPU driver dependency. Uses GDI `BitBlt` on Windows to copy the pixel buffer to the window surface.

- **Binary impact**: ~0 KB (minimal)
- **Presentation**: `BitBlt` to GDI device context
- **Best for**: Smallest possible binary, machines without GPU drivers

```toml
aurora_ui = { features = ["software"] }
```

### `GlowBackend` (feature: `opengl`)

OpenGL 3.3 rendering via `glow` + `glutin`. Uploads the CPU pixel buffer as a GL texture and draws a fullscreen quad. Presents via `SwapBuffers`, which bypasses `WM_PAINT` entirely on Windows.

- **Binary impact**: ~200 KB
- **Presentation**: OpenGL `SwapBuffers` via GPU compositor
- **Best for**: Fast startup, broad hardware compatibility, smooth resize

```toml
aurora_ui = { features = ["opengl"] }
```

### `WgpuBackend` (feature: `wgpu_backend`)

Vulkan/Metal/DX12 rendering via `wgpu`. Same hybrid approach — uploads CPU pixel buffer as a GPU texture, draws a fullscreen quad, presents via the swap chain. wgpu automatically selects the best graphics API per platform.

- **Binary impact**: ~2 MB
- **Presentation**: GPU swap chain (Vulkan/Metal/DX12)
- **Best for**: Future-proof, best per-platform rendering, modern GPU features
- **Platform APIs**: DX12 on Windows, Metal on macOS, Vulkan on Linux

```toml
aurora_ui = { features = ["wgpu_backend"] }
```

## Backend Selection

When multiple backends are enabled, priority is: **wgpu > opengl > software**. Only one backend is active at compile time via `#[cfg]` gates.

## Architecture

All three backends use a hybrid CPU/GPU approach:

1. **CPU rendering**: Your existing canvas code writes pixels to a `Vec<u32>` buffer (unchanged across all backends)
2. **GPU presentation**: The backend copies the buffer to the display — the mechanism differs per backend but the API is identical

This means switching backends requires zero changes to rendering code, widget code, or application code. Just change the feature flag in `Cargo.toml`.
