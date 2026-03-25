# [AuroraUI](Home)

AuroraUI is a cross-platform desktop UI framework that treats performance as a
first-class constraint — not an afterthought.

## Platform

- [App](App) - Application builder, windowing, and event loop

## Core

- [Color](Color) - Color utilities and color schemes

### Geometry

- [Rect](Rect) - Rectangle geometry
- [Point](Point) - Point geometry
- [Size](Size) - Size geometry
- [Edges](Edges) - Edge insets (padding, margins, borders)
- [Corners](Corners) - Corner radii for rounded rectangles

## GPU

- [GpuContext](GpuContext) - GPU surface abstraction and backends

## Render

- [Canvas](Canvas) - 2D drawing API

## Text

- [FontManager](FontManager) - Font loading and management
- [TextLayout](TextLayout) - Text shaping, measurement, and rendering
- [Text](Text) - Text widget

## Widgets

- [Layout](Layout) - Column, Row, Stack, Positioned
- [ScrollView](ScrollView) - Scrollable viewport with scrollbar
- [Button](Button) - Styled button with any child content
- [Image](Image) - Raster image display (PNG, JPEG)
- [Composite](Composite) - Stateful composites & `#[composite_widget]`

## Animation

- [Animation](Animation) - Tweens, easing, keyframes, timelines, and presets

## Integrations

- [Iconify](Iconify) - Compile-time icons from iconify.design
- [Fonts](Fonts) - Compile-time Google Fonts embedding
