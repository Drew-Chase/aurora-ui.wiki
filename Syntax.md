# Syntax

Regex-based syntax highlighting for code display. Lives in the `aurora_syntax` crate, feature-gated behind `syntax`.

Highlights source code into token spans with semantic types (keyword, string, comment, etc.). Used by the `CodeBlock` component to render colored code.

## Quick Start

```rust
use aurora_syntax::SyntaxSet;

let syntax = SyntaxSet::new();
let tokens = syntax.highlight("let x = 42;", "rust");

for (range, token_type) in &tokens {
    println!("{:?} => {:?}", &"let x = 42;"[range.clone()], token_type);
}
```

## Token Types

```rust
pub enum TokenType {
    Keyword,      // fn, let, if, for, pub, use, ...
    String,       // "hello", 'c'
    Comment,      // // line, /* block */
    Number,       // 42, 3.14, 0xFF
    Function,     // function names
    Type,         // struct, enum, type names
    Operator,     // +, -, =, ==, =>
    Punctuation,  // {, }, (, ), ;
    Attribute,    // #[derive], @decorator
    Tag,          // <div>, </span> (HTML/XML)
    Constant,     // true, false, None, null
    Plain,        // unclassified text
}
```

## Supported Languages

| Language | Key |
|----------|-----|
| Rust | `"rust"` |
| JavaScript | `"javascript"` or `"js"` |
| TypeScript | `"typescript"` or `"ts"` |
| Python | `"python"` or `"py"` |
| C | `"c"` |
| C++ | `"cpp"` or `"c++"` |
| Go | `"go"` |
| Java | `"java"` |
| JSON | `"json"` |
| HTML | `"html"` |
| XML | `"xml"` |
| CSS | `"css"` |
| Markdown | `"markdown"` or `"md"` |
| TOML | `"toml"` |
| YAML | `"yaml"` or `"yml"` |
| Bash | `"bash"` or `"sh"` |

## Usage with CodeBlock

The `CodeBlock` component uses `aurora_syntax` internally:

```rust
use aurora_ui::prelude::*;
use aurora_ui::aurora_widgets::components::code_block::CodeBlock;

CodeBlock::new("fn main() {\n    println!(\"Hello!\");\n}")
    .language("rust")
```
