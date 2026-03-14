# Composite

The `Composite<S>` struct is a stateful widget that rebuilds its child tree when state changes. It lives in the `aurora_widgets::composite` module.

Composite is the primary way to build interactive, stateful UI in AuroraUI. It pairs a state value of type `S` with a build function that produces the widget tree. When state is mutated via a `StateSetter`, the composite marks itself dirty and rebuilds its children on the next layout pass.

## Struct

```rust
pub struct Composite<S: 'static> {
    state: Rc<RefCell<S>>,
    build_fn: Box<dyn Fn(&S, StateSetter<S>) -> Box<dyn Widget>>,
    inner: Option<Box<dyn Widget>>,
    dirty: Rc<Cell<bool>>,
}
```

## Constructor

### `Composite::new(state, build_fn)`

Creates a new composite widget with initial state and a build function.

- `state: S` — the initial state value
- `build_fn: impl Fn(&S, StateSetter<S>) -> Box<dyn Widget> + 'static` — called to produce the child widget tree whenever the composite needs to rebuild

```rust
Composite::new(0i32, |count, set_state| {
    Box::new(Text::new(format!("Count: {count}")))
})
```

## StateSetter

`StateSetter<S>` is a handle for mutating state from callbacks. It implements `Clone`, so it can be shared across multiple event handlers.

```rust
pub struct StateSetter<S: 'static> {
    state: Rc<RefCell<S>>,
    dirty: Rc<Cell<bool>>,
}
```

### `set(f)`

Mutates the state and marks the composite as dirty for rebuild.

```rust
set_state.set(|state| state.count += 1);
```

The closure receives `&mut S`. After it returns, the composite's dirty flag is set, and the child tree will be rebuilt on the next layout pass.

## How It Works

1. On first layout, the build function runs with the initial state and produces a child widget tree
2. When a callback calls `set_state.set(...)`, the state is mutated and the dirty flag is set
3. On the next layout pass, the composite detects the dirty flag, reruns the build function with the new state, and replaces the child tree
4. Hover state and cursor are preserved across rebuilds

## Counter Example

This is the complete counter example from `examples/counter_example/src/main.rs`:

```rust
use aurora_ui::prelude::*;

fn main() {
    App::new()
        .title("Counter Example")
        .size((300, 150))
        .resizable(false)
        .position(WindowPosition::Center)
        .use_system_fonts()
        .font_options(FontOptions::new().family("Roboto"))
        .run(|window, _frame_info| {
            window.root(
                col!()
                    .spacing(10.0)
                    .align(Align::Center)
                    .justify(Justify::Center)
                    .child(
                        Text::new("Counter: ")
                            .font_weight(FontWeight::Black)
                            .height(24.0)
                            .font_size(24.0)
                            .align(Align::Center),
                    )
                    .child(counter()),
            );
        })
        .expect("Failed to run app");
}

#[derive(Default)]
struct CounterState {
    value: i32,
}

pub fn counter() -> impl Widget {
    Composite::new(CounterState::default(), move |state, set_state| {
        let decrement_setter = set_state.clone();
        let increment_setter = set_state.clone();

        Box::new(
            row!()
                .height(40)
                .width(150)
                .spacing(10.0)
                .justify(Justify::Center)
                .align(Align::Center)
                .child(button(ButtonOptions {
                    text_options: Text::new("-")
                        .font_size(20.0)
                        .align(Align::Center)
                        .justify(Justify::Center),
                    width: 40,
                    height: 40,
                    on_click: Box::new(move |_| {
                        decrement_setter.set(|prev| prev.value -= 1)
                    }),
                    ..ButtonOptions::default()
                }))
                .child(
                    Text::new(state.value.to_string())
                        .font_size(24.0)
                        .font_weight(FontWeight::Medium)
                        .justify(Justify::Center)
                        .align(Align::Center),
                )
                .child(button(ButtonOptions {
                    text_options: Text::new("+")
                        .font_size(20.0)
                        .align(Align::Center)
                        .justify(Justify::Center),
                    width: 40,
                    height: 40,
                    on_click: Box::new(move |_| {
                        increment_setter.set(|prev| prev.value += 1)
                    }),
                    ..ButtonOptions::default()
                })),
        )
    })
}
```

## Button as a Composite

The `button()` function uses `Composite` internally to manage hover state. This is a simpler example of the pattern:

```rust
pub fn button(options: ButtonOptions) -> impl Widget {
    Composite::new(ButtonState::default(), move |state, _set_state| {
        // Build different visuals based on state.is_hovering
        // TouchArea callbacks use set_state to update hover state
        Box::new(/* ... */)
    })
}
```

`ButtonOptions` configures the button:

```rust
pub struct ButtonOptions {
    pub text_options: Text,
    pub on_click: Box<dyn FnMut(&MouseClickEvent)>,
    pub width: u32,
    pub height: u32,
    pub background_color: Color,
    pub hover_background_color: Color,
    pub text_color: Color,
    pub text_hover_color: Color,
    pub border_radius: Corners,
}
```

`ButtonOptions` implements `Default` so you can override only the fields you need with `..Default::default()`.
