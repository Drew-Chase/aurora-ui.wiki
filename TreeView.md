# TreeView

A hierarchical data display widget with expand/collapse, selection, animated transitions, and optional connecting lines. Lives in `aurora_widgets::components::tree_view`.

## Building a Tree

Trees are built with `TreeNode::branch()` and `TreeNode::leaf()`:

```rust
use aurora_ui::aurora_widgets::components::tree_view::{TreeView, TreeNode};

TreeView::new()
    .node(TreeNode::branch("src", |b| {
        b.branch("components", |b| {
            b.leaf("Button.rs");
            b.leaf("Input.rs");
        });
        b.leaf("main.rs");
    }))
    .node(TreeNode::leaf("Cargo.toml"))
```

- `TreeNode::branch(label, builder_fn)` — creates a collapsible folder node
- `TreeNode::leaf(label)` — creates a terminal item node
- The builder closure receives a `&mut TreeNodeBuilder` for adding children

## Builder API

```rust
TreeView::new()
    .node(tree_node)              // Add a root-level node
    .indent(20.0)                 // Pixels per nesting level
    .item_height(28.0)            // Row height for each node
    .selected(vec![0, 1])         // Initially selected path
    .expanded(&[&[0]])            // Pre-expand nodes at these paths
    .show_lines(true)             // Draw connecting lines
    .line_color(Color::GRAY)      // Color of connecting lines
    .selected_bg(colors::accent())// Selected item background
    .hover_bg(Color::...)         // Hover background
    .text_color(Color::...)       // Label text color
    .icon_color(Color::...)       // Chevron icon color
    .width(400.0)                 // Fixed width
    .on_select(|path| {})         // Selection callback
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `indent` | `f32` | `20.0` | Indentation per nesting level |
| `item_height` | `f32` | `28.0` | Height of each tree item row |
| `show_lines` | `bool` | `false` | Draw connecting lines between nodes |
| `line_color` | `Color` | `border()` | Color of connecting lines |
| `selected_bg` | `Color` | `accent()` | Background for selected item |
| `hover_bg` | `Color` | `accent() 50%` | Background on hover |
| `text_color` | `Color` | `foreground()` | Label text color |
| `icon_color` | `Color` | `muted_foreground()` | Chevron icon color |

## Interaction

- **Click chevron**: Toggle expand/collapse for branch nodes
- **Click label**: Select the node (and toggle branches)
- **Hover**: Highlight row with hover background

## Selection

The `on_select` callback receives a path as `&[usize]` — the indices from root to the selected node:

```rust
TreeView::new()
    .on_select(|path| {
        // path = [0, 1, 2] means root[0].children[1].children[2]
        println!("Selected: {path:?}");
    })
```

## Pre-expanding Nodes

Use `.expanded()` to open specific branches on creation:

```rust
TreeView::new()
    .node(TreeNode::branch("root", |b| {
        b.branch("sub", |b| b.leaf("item"));
    }))
    .expanded(&[&[0], &[0, 0]])  // Expand root and its first child
```
