# Threading

Aurora UI's threading model keeps widgets on the main thread while providing safe primitives for background work. State management types (`StateSetter`, `ScrollState`) are `Send + Sync`, and `TaskSpawner` handles the communication between background threads and the event loop.

## Thread Safety Model

| Layer | Thread safety | Rationale |
|---|---|---|
| **Widget tree** | Main thread only | Rendering and layout are inherently single-threaded |
| **StateSetter\<S\>** | `Send + Sync` (when `S: Send`) | Allows background threads to mutate state |
| **ScrollState** | `Send + Sync` | Lock-free atomic offset sharing |
| **TaskSpawner** | `Clone + Send + Sync` | Spawns work and wakes the event loop |
| **Callbacks** (`on_click`, etc.) | Main thread only | Closures capture local widget state |

## StateSetter

`StateSetter<S>` is the handle returned by `Composite::new`. Since it wraps `Arc<Mutex<S>>` and `Arc<AtomicBool>`, it is `Send + Sync` when `S: Send`. This means you can move or clone it into `std::thread::spawn` closures.

```rust
use aurora_ui::prelude::*;

Composite::new(0i32, move |&count, set_state| {
    let setter = set_state.clone();
    Box::new(
        button!("Increment from thread").on_click(move |_| {
            let setter = setter.clone();
            std::thread::spawn(move || {
                setter.set(|c| *c += 1);
            });
        })
    )
})
```

After `set()` is called, the composite's dirty flag is set and the child tree rebuilds on the next layout pass. If called from a background thread, pair with `TaskSpawner` to ensure a redraw is requested.

## TaskSpawner

`TaskSpawner` spawns background threads and ensures the event loop is woken when work completes. Obtain one from `AppWindow::task_spawner()` or `AppContext::task_spawner()`.

### `spawn(task)`

Runs a closure on a background thread. When it finishes, requests a redraw on the associated window.

```rust
let spawner = window.task_spawner();
let setter = set_state.clone();

button!("Load").on_click(move |_| {
    let setter = setter.clone();
    spawner.spawn(move || {
        let data = std::fs::read_to_string("data.csv").unwrap();
        setter.set(|s| s.content = data);
    });
});
```

### `spawn_with_callback(task, on_complete)`

Runs `task` on a background thread, then runs `on_complete` **on the main thread** with the result.

```rust
let spawner = window.task_spawner();
let setter = set_state.clone();

spawner.spawn_with_callback(
    || expensive_computation(), // background thread
    move |result| {             // main thread
        setter.set(|s| s.answer = result);
    },
);
```

This is useful when the completion callback needs to interact with main-thread-only resources or when you want to guarantee the callback runs on the UI thread.

## Typical Pattern

```rust
use aurora_ui::prelude::*;

#[derive(Default)]
struct AppState {
    status: String,
    loading: bool,
}

fn my_widget(spawner: TaskSpawner) -> impl Widget {
    Composite::new(AppState::default(), move |state, set_state| {
        let spawner = spawner.clone();
        let setter = set_state.clone();
        let is_loading = state.loading;

        let label = if state.loading {
            "Loading...".to_string()
        } else {
            state.status.clone()
        };

        Box::new(
            col!()
                .child(Text::new(label).font_size(16.0).height(24.0))
                .child(
                    button!("Go").on_click(move |_| {
                        if is_loading { return; }
                        setter.set(|s| s.loading = true);
                        let setter = setter.clone();
                        spawner.spawn(move || {
                            // Background work
                            std::thread::sleep(std::time::Duration::from_secs(1));
                            setter.set(|s| {
                                s.loading = false;
                                s.status = "Done!".to_string();
                            });
                        });
                    }),
                ),
        )
    })
}
```

## Important Notes

- **Don't call `set()` during `build`**: Calling `StateSetter::set()` inside the build function (the closure passed to `Composite::new`) will deadlock because the state mutex is already held during the build phase. Always mutate state from event callbacks or background threads.
- **Redraw timing**: When `set()` is called from a background thread via `TaskSpawner::spawn()`, the redraw is requested automatically when the spawned closure finishes. The UI will update on the next frame.
- **Widget callbacks stay single-threaded**: Closures passed to `on_click`, `on_hover`, etc. do not need to be `Send`. They run on the main thread during event dispatch.
