# [AuroraUI](Home)

AuroraUI is a cross-platform desktop UI framework that treats performance as a
first-class constraint — not an afterthought.

## Platform

- [App](App) - Application builder, windowing, and event loop
- [MultiWindow](MultiWindow) - Window spawning, modals, messaging
- [Native Menu](NativeMenu) - OS menu bars (`menu` feature)
- [System Tray](SystemTray) - System tray icons (`tray` feature)
- [Threading](Threading) - Background tasks, thread-safe state

## Core

- [Color](Color) - Color utilities and color schemes
- [Undo / Redo](UndoRedo) - UndoStack and text input undo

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
- [VirtualList](VirtualList) - Virtualized list for large datasets
- [AutoComplete](AutoComplete) - Text input with suggestion dropdown
- [Button](Button) - Styled button with any child content
- [BoxWidget](BoxWidget) - Colored rectangle container
- [TextInput](TextInput) - Single-line text input
- [TouchArea](TouchArea) - Invisible hit-testing region
- [Drag & Drop](DragDrop) - Draggable sources and drop zones
- [ContentSwitch](ContentSwitch) - Conditional child display
- [Image](Image) - Raster image display (PNG, JPEG)
- [Composite](Composite) - Stateful composites & `#[composite_widget]`
- [TreeView](TreeView) - Hierarchical data with expand/collapse

## Components

- [Display](Display) - Badge, Card, Alert, Progress, Spinner, Kbd, and more
- [Stepper](Stepper) - Step-by-step progress indicator
- [Forms](Forms) - Checkbox, Switch, Slider, RadioGroup, Tabs, Accordion, and more
- [SegmentedControl](SegmentedControl) - iOS-style segmented toggle bar
- [NumberInput](NumberInput) - Numeric input with +/- buttons
- [RichTextEditor](RichTextEditor) - Rich text editing with bold/italic/underline
- [Form Validation](FormValidation) - Validators, error states, form-level validation
- [Overlays](Overlays) - Tooltip, Popover, Dialog, DropdownMenu, Select, Toast
- [Sheet](Sheet) - Slide-in panel from screen edge
- [TagInput](TagInput) - Multi-value input with removable tags
- [SplitPane](SplitPane) - Resizable split view with drag handle
- [ColorPicker](ColorPicker) - Color selection with hex/RGB
- [TimePicker](TimePicker) - Time selection with hour/minute spinners
- [DateRangePicker](DateRangePicker) - Dual-calendar date range selection
- [DateTimePicker](DateTimePicker) - Combined date and time selection
- [Data & Advanced](DataDisplay) - Table, Calendar, Combobox, Command, and more

## Theme

- [Theme](Theme) - Color profiles, slots, and runtime switching

## Animation

- [Animation](Animation) - Tweens, easing, keyframes, timelines, and presets

## Code

- [Syntax](Syntax) - Syntax highlighting for 16+ languages

## Accessibility

- [Accessibility](Accessibility) - Screen reader support via AccessKit

## Internationalization

- [i18n](i18n) - Locale detection, message formatting, RTL layout

## Integrations

- [Iconify](Iconify) - Compile-time icons from iconify.design
- [Fonts](Fonts) - Compile-time Google Fonts embedding
