# Undo / Redo

Aurora UI provides a generic `UndoStack<S>` and built-in undo/redo for `TextInput` and `TextArea`.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+Z | Undo |
| Ctrl+Shift+Z | Redo |
| Ctrl+Y | Redo (alternative) |

Both `TextInput` and `TextArea` handle these out of the box. No configuration needed.

## Undo Grouping

Consecutive character insertions are grouped into a single undo step:

- Typing "hello" = 1 undo entry (not 5)
- Pressing Backspace = separate entry
- Typing more after Backspace = new entry
- Paste (Ctrl+V) = separate entry
- Cut (Ctrl+X) = separate entry

This matches the behavior of standard text editors.

---

## UndoStack API

`UndoStack<S>` lives in `aurora_core::undo` and is re-exported in the prelude. It stores state snapshots and provides undo/redo operations.

```rust
use aurora_ui::prelude::*;

let mut stack = UndoStack::new();
let mut value = String::from("hello");

// Save state before mutation
stack.push(value.clone());
value.push_str(" world");

// Undo
if let Some(prev) = stack.undo(value.clone()) {
    value = prev;
}
assert_eq!(value, "hello");

// Redo
if let Some(next) = stack.redo(value.clone()) {
    value = next;
}
assert_eq!(value, "hello world");
```

### Methods

| Method | Description |
|--------|-------------|
| `UndoStack::new()` | Create with default max depth (100) |
| `UndoStack::with_max_depth(n)` | Create with custom max depth |
| `.push(state)` | Save snapshot before mutation; clears redo stack |
| `.undo(current) -> Option<S>` | Restore previous state; saves current to redo |
| `.redo(current) -> Option<S>` | Restore next state; saves current to undo |
| `.can_undo()` | Returns true if undo is available |
| `.can_redo()` | Returns true if redo is available |
| `.clear()` | Clears both stacks |

### App-Level Undo

Use `UndoStack` for custom application undo by storing your own state type:

```rust
#[derive(Clone)]
struct AppState {
    items: Vec<String>,
    selected: Option<usize>,
}

let mut undo = UndoStack::new();
let mut state = AppState { items: vec![], selected: None };

// Before a mutation
undo.push(state.clone());
state.items.push("new item".into());

// Undo
if let Some(prev) = undo.undo(state.clone()) {
    state = prev; // items is empty again
}
```

The max depth (default 100) bounds memory. Oldest entries are dropped when the stack exceeds the limit.
