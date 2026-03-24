# Composite

The `Composite<S>` struct is a stateful widget that rebuilds its child tree when state changes. It lives in the `aurora_widgets::composite` module.

Composite is the primary way to build interactive, stateful UI in AuroraUI. It pairs a state value of type `S` with a build function that produces the widget tree. When state is mutated via a `StateSetter`, the composite marks itself dirty and rebuilds its children on the next layout pass.

## `#[composite_widget]` Macro

The recommended way to build reusable composite widgets. The macro generates builder setters, `new()`, and a full `Widget` implementation.

```rust
use aurora_ui::prelude::*;

#[composite_widget]
pub struct ToggleSwitch {
    pub on_color: Color,
    pub off_color: Color,
    pub knob_color: Color,
}

impl Default for ToggleSwitch {
    fn default() -> Self {
        Self {
            on_color: Color::from_hex(0x4CAF50, false),
            off_color: Color::from_hex(0x9E9E9E, false),
            knob_color: Color::from_hex(0xFFFFFF, false),
            __composite_inner: None,
        }
    }
}

impl CompositeBuilder for ToggleSwitch {
    fn build(&self) -> Box<dyn Widget> {
        let on_color = self.on_color;
        let off_color = self.off_color;
        Box::new(Composite::new(false, move |&is_on, set_state| {
            let setter = set_state.clone();
            let color = if is_on { on_color } else { off_color };
            Box::new(
                TouchArea::new()
                    .on_click(move |_| setter.set(|on| *on = !*on))
                    .child(BoxWidget::new().background_color(color)),
            )
        }))
    }
}

// Usage:
ToggleSwitch::new().on_color(Color::BLUE)
```

### What the macro generates

- `__composite_inner` field — internal storage for the built widget tree
- `pub fn new() -> Self` — constructor (calls `Default::default()`)
- Builder setters for every `pub` field (e.g. `.on_color(Color::RED)`)
- `impl Widget` — lazily calls `CompositeBuilder::build()` on first layout, then delegates

### Field attributes

Use `#[composite(...)]` on fields to customize setter generation:

| Attribute | Effect |
|---|---|
| `#[composite(skip)]` | No setter generated |
| `#[composite(rename = "bg")]` | Setter uses `bg` instead of the field name |
| `#[composite(into)]` | Parameter becomes `impl Into<FieldType>`, calls `.into()` |
| `#[composite(with_types = "impl Into<String>")]` | Explicit parameter type, calls `.into()` |

### `Default` implementation

The macro adds a hidden `__composite_inner` field. Your `Default` impl must include `__composite_inner: None`:

```rust
impl Default for MyWidget {
    fn default() -> Self {
        Self {
            my_field: 42,
            __composite_inner: None,
        }
    }
}
```

## `#[derive(CompositeWidget)]`

A simpler alternative when you only need builder setters without the automatic `Widget` impl. Generates setter methods for all `pub` fields.

```rust
#[derive(Default, CompositeWidget)]
pub struct CardOptions {
    pub width: u32,
    pub height: u32,
    #[composite(into)]
    pub title: String,
}

// Usage:
let opts = CardOptions::default().width(200).title("Hello");
```

## Raw `Composite<S>`

For inline stateful widgets where a reusable struct isn't needed.

### Constructor

#### `Composite::new(state, build_fn)`

- `state: S` — the initial state value
- `build_fn: impl Fn(&S, StateSetter<S>) -> Box<dyn Widget> + 'static` — produces the child tree

```rust
Composite::new(0i32, |count, set_state| {
    Box::new(Text::new(format!("Count: {count}")))
})
```

### `StateSetter<S>`

A handle for mutating state from callbacks. Implements `Clone` for sharing across handlers.

#### `set(f)`

Mutates state and marks the composite dirty for rebuild.

```rust
set_state.set(|state| state.count += 1);
```

### How it works

1. On first layout, the build function runs and produces a child widget tree
2. When a callback calls `set_state.set(...)`, the state is mutated and the dirty flag is set
3. On the next layout pass, the build function reruns with the new state and replaces the child tree

## Counter Example

```rust
use aurora_ui::prelude::*;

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
                .child(
                    button!("-")
                        .width(40)
                        .height(40)
                        .on_click(move |_| decrement_setter.set(|prev| prev.value -= 1)),
                )
                .child(
                    Text::new(state.value.to_string())
                        .font_size(24.0)
                        .font_weight(FontWeight::Medium)
                        .justify(Justify::Center)
                        .align(Align::Center),
                )
                .child(
                    button!("+")
                        .width(40)
                        .height(40)
                        .on_click(move |_| increment_setter.set(|prev| prev.value += 1)),
                ),
        )
    })
}
```
