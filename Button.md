# Button

A styled button widget that wraps any child content. Uses `#[composite_widget]` internally and manages hover state via a `Composite`. Lives in `aurora_widgets::interactables::button`.

Button works without the `text` feature — only the `.text()` convenience method requires it.

## `button!` Macro

The `button!` macro is the quickest way to create a button:

```rust
// Text button (requires text feature):
button!("Click me")

// Any widget as child:
button!(Image::new(my_image))
```

String literals are passed to `Button::text()`. All other expressions are passed to `Button::child()`.

## Builder API

```rust
Button::new()
    .child(my_widget)           // any impl Widget
    .width(200)
    .height(50)
    .background_color(Color::RED)
    .hover_background_color(Color::from_hex(0xcc0000, false))
    .border_radius(Corners::all(8.0))
    .hover_cursor(CursorIcon::Pointer)
    .on_click(|event| println!("clicked at {:?}", event.position))
    .on_hover(|hovering| println!("hover: {hovering}"))
```

## Methods

### `.child(widget)`

Sets any widget as the button's child content.

```rust
Button::new().child(BoxWidget::new().width(20).height(20).background_color(Color::RED))
```

### `.text(text)` <sup>requires `text` feature</sup>

Sets a centered text label. Convenience for `.child(Text::new(text).align(Center).justify(Center))`.

```rust
Button::new().text("Submit")
```

### `.on_click(f)`

Sets the click callback. Fires on mouse release inside the button bounds.

```rust
Button::new().on_click(|event: &MouseClickEvent| {
    println!("clicked at {:?}", event.position);
})
```

### `.on_hover(f)`

Sets the hover callback. Receives `true` when the cursor enters the button, `false` when it leaves.

```rust
Button::new().on_hover(|hovering: bool| {
    if hovering { println!("entered") } else { println!("left") }
})
```

## Properties

All `pub` fields have auto-generated builder setters:

| Property | Type | Default | Description |
|---|---|---|---|
| `width` | `u32` | `100` | Button width in pixels |
| `height` | `u32` | `50` | Button height in pixels |
| `background_color` | `Color` | `#cccccc` | Background in normal state |
| `hover_background_color` | `Color` | `#bbbbbb` | Background when hovered |
| `border_radius` | `Corners` | `4.0` all | Corner radii |
| `hover_cursor` | `CursorIcon` | `Pointer` | Cursor when hovering |

## Full Example

```rust
use aurora_ui::prelude::*;

fn main() {
    App::new()
        .title("Button Example")
        .font(include_bytes!("Roboto-Regular.ttf"))
        .run(|window, _frame_info| {
            window.root(
                col!()
                    .spacing(10.0)
                    .align(Align::Center)
                    .justify(Justify::Center)
                    .child(
                        button!("Test")
                            .on_click(|event| {
                                println!("Button clicked at {:?}", event.position);
                            })
                            .on_hover(|hovering| {
                                println!("Hover: {hovering}");
                            }),
                    ),
            );
        })
        .expect("Failed to run app");
}
```
