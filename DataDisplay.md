# Data & Advanced Components

Components for displaying structured data and complex interactions. All live in `aurora_widgets::components` and require the `text` feature. Some require additional features (`animate`, `syntax`).

---

## Table

A data table with headers, rows, and optional striped rows.

```rust
Table::new()
    .headers(vec!["Name", "Role", "Status"])
    .row(vec!["Alice", "Engineer", "Active"])
    .row(vec!["Bob", "Designer", "Away"])
    .striped(true)
```

| Method | Description |
|--------|-------------|
| `headers(Vec<impl Into<String>>)` | Column headers |
| `row(Vec<impl Into<String>>)` | Add a data row |
| `row_height(f32)` | Row height |
| `header_height(f32)` | Header row height |
| `column_widths(Vec<f32>)` | Explicit column widths |
| `striped(bool)` | Alternate row backgrounds |
| `border_color(Color)` | Cell border color |
| `width(f32)` | Fixed table width |

---

## DataTable

An enhanced table with sorting, pagination, and row selection.

```rust
DataTable::new()
    .headers(vec!["Name", "Email", "Role"])
    .row(vec!["Alice", "alice@example.com", "Admin"])
    .row(vec!["Bob", "bob@example.com", "User"])
    .sortable(true)
    .page_size(10)
```

---

## Breadcrumb

A navigation trail showing the current location in a hierarchy.

```rust
Breadcrumb::new()
    .item("Home", || navigate_to("/"))
    .item("Products", || navigate_to("/products"))
    .item("Details", || {})  // current page (no action)
```

---

## Pagination

Page navigation controls for paginated content.

```rust
Pagination::new()
    .total_pages(10)
    .current_page(1)
    .on_change(|page| println!("Page: {page}"))
```

---

## Resizable

A container with a draggable resize handle.

```rust
Resizable::new()
    .child(Text::new("Resize me"))
    .min_width(100.0)
    .max_width(500.0)
```

---

## Sidebar

A sidebar layout with a collapsible panel and main content area.

```rust
Sidebar::new()
    .sidebar(navigation_widget)
    .content(main_content)
    .width(250.0)
```

---

## ScrollArea

A lightweight scrollable area (alias/wrapper around ScrollView for component consistency).

```rust
ScrollArea::new()
    .height(300.0)
    .child(long_content)
```

---

## Calendar

A month-view calendar for date selection.

```rust
Calendar::new()
    .on_select(|year, month, day| println!("Selected: {year}-{month}-{day}"))
```

---

## DatePicker

A date input that opens a Calendar dropdown.

```rust
DatePicker::new()
    .placeholder("Select a date")
    .on_change(|date| println!("Date: {date:?}"))
```

---

## Carousel

An image/content carousel with previous/next navigation.

```rust
Carousel::new()
    .item(Image::new(slide_1))
    .item(Image::new(slide_2))
    .item(Image::new(slide_3))
```

---

## Combobox

A searchable dropdown that combines a text input with a select list.

```rust
Combobox::new()
    .placeholder("Search frameworks...")
    .option("Aurora")
    .option("React")
    .option("Vue")
    .on_change(|index| println!("Selected: {index}"))
```

---

## Command

A command palette (Ctrl+K style) for keyboard-driven navigation.

```rust
Command::new()
    .item("New File", || create_file())
    .item("Open File", || open_file())
    .item("Settings", || open_settings())
```

---

## Menubar

A horizontal application menu bar with dropdown sub-menus.

```rust
Menubar::new()
    .menu("File", vec![
        MenuItem::action("New", || {}),
        MenuItem::action("Open", || {}),
        MenuItem::separator(),
        MenuItem::action("Exit", || {}),
    ])
    .menu("Edit", vec![
        MenuItem::action("Undo", || {}),
        MenuItem::action("Redo", || {}),
    ])
```

---

## NavigationMenu

A horizontal navigation bar with dropdown panels.

```rust
NavigationMenu::new()
    .item("Getting Started", getting_started_panel)
    .item("Components", components_panel)
    .item("API", api_panel)
```

---

## InputOtp

A one-time password input with individual character slots.

```rust
InputOtp::new()
    .length(6)
    .on_complete(|code| println!("OTP: {code}"))
```

---

## CodeBlock <sup>requires `syntax` feature</sup>

A syntax-highlighted code display block. See [Syntax](Syntax) for language support.

```rust
CodeBlock::new("fn main() {\n    println!(\"Hello!\");\n}")
    .language("rust")
    .show_line_numbers(true)
```

---

## Item

A generic list item with optional leading/trailing content.

```rust
Item::new()
    .leading(Avatar::new().initials("A"))
    .content(Text::new("Alice"))
    .trailing(Badge::new("Admin"))
```
