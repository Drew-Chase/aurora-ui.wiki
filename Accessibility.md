# Accessibility

Aurora UI integrates with [AccessKit](https://github.com/AccessKit/accesskit) to expose the widget tree to platform accessibility APIs. When the `a11y` feature is enabled, the framework automatically builds an accessibility tree after each layout cycle and pushes it to the native screen reader via `accesskit_winit`.

**Requires:** `a11y` feature flag

## Quick Start

Add the `a11y` feature to your `Cargo.toml`:

```toml
aurora_ui = { version = "0.1", features = ["software", "text", "a11y"] }
```

That's it. All built-in widgets already declare their semantic roles, labels, values, and states. Screen readers (NVDA, Narrator, VoiceOver, Orca) will see them automatically.

## How It Works

1. Each widget implements `access_info()` on the `Widget` trait, returning a `NodeInfo` that describes its role, label, value, and state.
2. After every `layout_and_paint()` cycle, the platform layer walks the widget tree and builds an AccessKit `TreeUpdate`.
3. The `accesskit_winit::Adapter` pushes the update to the platform's native accessibility API.
4. Action requests from assistive technology (focus, click) are translated into `WidgetEvent`s and dispatched through the normal event system.

### Transparent Nodes

Layout wrappers like `Column`, `Row`, `Stack`, `Positioned`, `BoxWidget`, and `TouchArea` return `NodeInfo::transparent()` by default. Transparent nodes are skipped in the accessibility tree — their children are promoted directly into the parent's child list. This keeps the tree clean and navigable.

## Built-in Widget Roles

Every built-in widget declares an appropriate AccessKit role:

### Interactive

| Widget | Role | Exposed State |
|--------|------|---------------|
| `Button` | `Button` | Label from `.text()` |
| `TextInput` | `TextInput` | Value (masked for password), label from placeholder |
| `TextArea` | `MultilineTextInput` | Value, label from placeholder |
| `Checkbox` | `CheckBox` | Toggled, label, disabled |
| `Switch` | `Switch` | Toggled |
| `Slider` | `Slider` | Numeric value, min, max, step |
| `RadioGroup` | `RadioGroup` | — |
| `Toggle` | `Button` | Toggled (pressed) |
| `Select` | `ComboBox` | Expanded, selected value, placeholder |
| `Combobox` | `ComboBox` | Expanded, selected value |
| `InputOtp` | `Group` | Label: "One-time password" |

### Display

| Widget | Role | Exposed State |
|--------|------|---------------|
| `Text` | `Label` | Label from text content |
| `Label` | `Label` | Label from text |
| `Badge` | `Label` | Label from text |
| `Kbd` | `Label` | Label from text |
| `Typography` | `Heading` | Label from text |
| `Progress` | `ProgressIndicator` | Numeric value (0.0 - 1.0) |
| `Spinner` | `ProgressIndicator` | Label: "Loading" |
| `Alert` | `Alert` | Live: Polite, label from title, description |
| `Avatar` | `Image` | Label from initials |
| `Image` | `Image` | — |
| `Svg` | `Image` | — |
| `Separator` | `Splitter` | — |
| `CodeBlock` | `Code` | — |

### Navigation

| Widget | Role | Exposed State |
|--------|------|---------------|
| `Tabs` | `TabList` | — |
| `Breadcrumb` | `Navigation` | Label: "Breadcrumb" |
| `Pagination` | `Navigation` | Label: "Pagination" |
| `NavigationMenu` | `Navigation` | — |
| `Menubar` | `MenuBar` | — |

### Overlay

| Widget | Role | Exposed State |
|--------|------|---------------|
| `Dialog` | `Dialog` | Modal, hidden when closed, label from title |
| `Tooltip` | `Tooltip` | Label from text |
| `Popover` | `Dialog` | Hidden when closed |
| `HoverCard` | `Tooltip` | Hidden when not hovered |
| `Toast` | `Alert` | Live: Polite, label from title, description from message |
| `DropdownMenu` | `Menu` | Hidden when closed |

### Data

| Widget | Role |
|--------|------|
| `Table` | `Table` |
| `DataTable` | `Table` |
| `Item` | `ListItem` |

### Container / Layout

| Widget | Role |
|--------|------|
| `Card` | `Group` |
| `Accordion` | `Group` |
| `Collapsible` | `DisclosureTriangle` (expanded state, label from title) |
| `Calendar` | `Group` (label: "Calendar") |
| `DatePicker` | `Group` (label: "Date picker", expanded state) |
| `Carousel` | `Group` (label: "Carousel") |
| `Sidebar` | `Complementary` |
| `ScrollView` | `ScrollView` |
| `Resizable` | `Splitter` |

### Transparent (no accessibility node)

`Column`, `Row`, `Stack`, `Positioned`, `BoxWidget`, `TouchArea`, `ContentSwitch`, `AspectRatio`, `Empty`, `Skeleton`, `ScrollArea`

## Custom Widgets

### Overriding `access_info()`

If you implement the `Widget` trait directly, override `access_info()` to declare your widget's semantics:

```rust
use aurora_widgets::widgets::Widget;

struct MyRating {
    value: u8,
    max: u8,
}

impl Widget for MyRating {
    // ... layout, paint, children, event ...

    #[cfg(feature = "a11y")]
    fn access_info(&self) -> aurora_a11y::NodeInfo {
        aurora_a11y::NodeInfo::new(aurora_a11y::accesskit::Role::Slider)
            .with_label("Rating")
            .with_numeric_value(self.value as f64)
            .with_numeric_range(0.0, self.max as f64)
            .with_numeric_step(1.0)
    }
}
```

### Composite Widgets

If your widget uses `#[composite_widget]` and `CompositeBuilder`, override `access_info()` on the `CompositeBuilder` trait instead:

```rust
impl CompositeBuilder for MyCard {
    fn build(&self) -> Box<dyn Widget> {
        // ... build widget tree ...
    }

    #[cfg(feature = "a11y")]
    fn access_info(&self) -> aurora_a11y::NodeInfo {
        aurora_a11y::NodeInfo::new(aurora_a11y::accesskit::Role::Group)
            .with_label(self.title.clone())
    }
}
```

## NodeInfo API

`aurora_a11y::NodeInfo` uses a builder pattern:

```rust
use aurora_a11y::NodeInfo;
use aurora_a11y::accesskit::{Role, Toggled, Live};

// Simple label
NodeInfo::new(Role::Label).with_label("Hello")

// Checkbox with state
NodeInfo::new(Role::CheckBox)
    .with_label("Accept terms")
    .with_checked(true)
    .with_disabled()

// Slider with range
NodeInfo::new(Role::Slider)
    .with_numeric_value(50.0)
    .with_numeric_range(0.0, 100.0)
    .with_numeric_step(1.0)

// Dialog
NodeInfo::new(Role::Dialog)
    .with_label("Confirm delete")
    .with_modal()
    .with_hidden() // when closed

// Live region
NodeInfo::new(Role::Alert)
    .with_live(Live::Polite)
    .with_label("3 new messages")

// Transparent (no node in a11y tree, children promoted)
NodeInfo::transparent()
```

### Available Methods

| Method | Type | Description |
|--------|------|-------------|
| `with_label(s)` | `String` | Accessible name |
| `with_value(s)` | `String` | Current value (text inputs) |
| `with_description(s)` | `String` | Accessible description |
| `with_checked(bool)` | `Toggled` | Checked/unchecked state |
| `with_toggled(Toggled)` | `Toggled` | Toggled with Mixed support |
| `with_numeric_value(f64)` | `f64` | Current numeric value |
| `with_numeric_range(min, max)` | `f64, f64` | Value bounds |
| `with_numeric_step(f64)` | `f64` | Step increment |
| `with_live(Live)` | `Live` | Live region (Polite, Assertive) |
| `with_expanded(bool)` | `bool` | Expanded/collapsed |
| `with_modal()` | flag | Modal dialog |
| `with_hidden()` | flag | Hidden from a11y tree |
| `with_disabled()` | flag | Disabled/inactive |
| `with_read_only()` | flag | Read-only |
| `with_selected()` | flag | Selected |

## Architecture

```
┌──────────────────────────────────────────────────┐
│  Platform Accessibility API                      │
│  (MSAA/UIA, NSAccessibility, AT-SPI)             │
├──────────────────────────────────────────────────┤
│  accesskit_winit::Adapter                        │
│  (event forwarding, tree updates)                │
├──────────────────────────────────────────────────┤
│  aurora_platform::a11y                           │
│  (tree walker, action → WidgetEvent translation) │
├──────────────────────────────────────────────────┤
│  Widget::access_info() → NodeInfo                │
│  (per-widget semantic declarations)              │
├──────────────────────────────────────────────────┤
│  aurora_a11y::NodeInfo → accesskit::Node          │
│  (builder + conversion)                          │
└──────────────────────────────────────────────────┘
```

## Known Limitations

- **Per-widget bounds are approximate.** The current layout system does not track individual widget rectangles after the layout phase, so all accessibility nodes share the window's bounds. Screen reader navigation works correctly via the tree structure; spatial hit-testing may be imprecise.
- **No text selection exposure.** TextInput selection state is not yet exposed to AccessKit. Screen readers can read the value but cannot query or manipulate the selection range.
- **No live announcements.** Widgets like Toast and Alert declare `Live::Polite` on their node, but the framework does not yet send targeted announcements when content changes dynamically.

These limitations are tracked for future improvement.

## Testing

### Windows

Test with [NVDA](https://www.nvaccess.org/) (free) or the built-in Narrator (Win+Ctrl+Enter):

1. Build with `a11y` feature: `cargo run --features "text,a11y"`
2. Start NVDA or Narrator
3. Tab through widgets — the screen reader should announce roles and labels

### macOS

Test with VoiceOver (Cmd+F5). Navigate with VO+arrow keys.

### Linux

Test with Orca. Ensure AT-SPI is enabled in your desktop environment.
