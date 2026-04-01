# Form Validation

Aurora UI provides a composable validation system for form fields. The `Validator` trait, built-in validators, and `FormValidator` live in `aurora_widgets::validation` and are re-exported via the prelude.

## Quick Start

```rust
use aurora_ui::prelude::*;

// Single field validation
let chain = ValidatorChain::new()
    .with(Required::new())
    .with(Email::new());

assert!(chain.validate("user@example.com").is_ok());
assert!(chain.validate("").is_err());

// Multi-field validation
let form = FormValidator::new()
    .field("email", ValidatorChain::new().with(Required::new()).with(Email::new()))
    .field("password", ValidatorChain::new().with(Required::new()).with(MinLength::new(8)));

let errors = form.validate(&[("email", "bad"), ("password", "short")]);
// errors: {"email": ["Invalid email address"], "password": ["Must be at least 8 characters"]}
```

---

## Validator Trait

```rust
pub trait Validator: Send + Sync {
    fn validate(&self, value: &str) -> Result<(), Vec<String>>;
}
```

Any closure matching `Fn(&str) -> ValidationResult + Send + Sync` also implements `Validator`:

```rust
let chain = ValidatorChain::new()
    .with(|value: &str| -> ValidationResult {
        if value.contains('!') { Ok(()) }
        else { Err(vec!["Must contain '!'".into()]) }
    });
```

---

## Built-in Validators

| Validator | Constructor | Validates |
|-----------|-------------|-----------|
| `Required` | `Required::new()` | Non-empty after trimming whitespace |
| `MinLength` | `MinLength::new(n)` | At least `n` characters |
| `MaxLength` | `MaxLength::new(n)` | At most `n` characters |
| `Email` | `Email::new()` | Contains `@` with text on both sides and `.` in domain |
| `NumericRange` | `NumericRange::new(min, max)` | Parses as number in `[min, max]` |
| `Pattern` | `Pattern::new(regex, msg)` | Matches regex (requires `regex` feature) |
| `Custom` | `Custom::new(closure)` | Wraps any validation closure |

All built-in validators skip empty values (except `Required`). Chain `Required` first to reject blanks.

Each validator has a `.message()` builder to customize the error text:

```rust
MinLength::new(8).message("Password too short")
```

---

## ValidatorChain

Chains multiple validators. All validators run and all errors are collected (not short-circuiting):

```rust
let chain = ValidatorChain::new()
    .with(Required::new())
    .with(MinLength::new(3))
    .with(MaxLength::new(50));

match chain.validate("") {
    Ok(()) => println!("valid"),
    Err(errors) => {
        // errors contains messages from both Required and MinLength
        for e in &errors { println!("  - {e}"); }
    }
}
```

---

## FormValidator

Validates multiple named fields at once. Returns a `HashMap<String, Vec<String>>` of field names to their errors:

```rust
let form = FormValidator::new()
    .field("email", ValidatorChain::new().with(Required::new()).with(Email::new()))
    .field("age", ValidatorChain::new().with(NumericRange::new(0.0, 150.0)));

let errors = form.validate(&[("email", "user@test.com"), ("age", "200")]);
assert!(!errors.contains_key("email")); // valid
assert!(errors.contains_key("age"));    // out of range

// Quick check:
assert!(!form.is_valid(&[("email", "user@test.com"), ("age", "200")]));
```

Missing fields are validated as empty strings.

---

## Error State on Widgets

All form widgets support `.error(bool)` to show a red (destructive) border:

| Widget | Method | Effect |
|--------|--------|--------|
| `TextInput` | `.error(true)` | Red border instead of default/focus |
| `TextArea` | `.error(true)` | Red border |
| `Select` | `.error(true)` | Red border |
| `Combobox` | `.error(true)` | Red border |
| `InputGroup` | `.error(true)` | Red border |

`TextInput` also supports `.border_color(Color)` and `.border_width(u32)` for further customization.

---

## Field Component

The `Field` wrapper renders a label, input, description, and error message in a vertical stack:

```rust
Field::new("Email")
    .required(true)                              // adds * to label
    .description("We'll never share your email") // grey helper text
    .error("Invalid email address")              // red error text
    .input(TextInput::new().error(true))         // red border on input
    .width(400.0)
```

Error messages render in the theme's destructive color (`colors::destructive()`).

---

## Regex Feature

The `Pattern` validator requires the `regex` feature:

```toml
aurora_ui = { features = ["regex"] }
```

```rust
use aurora_ui::prelude::*;

let chain = ValidatorChain::new()
    .with(Pattern::new(r"^\d{3}-\d{4}$", "Must be format: 123-4567"));
```

---

## Full Example

See `examples/form_validation_example/` for a complete runnable demo with email and password fields, real-time validation, error states, and form submission.
