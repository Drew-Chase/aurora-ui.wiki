# Animation

The `aurora_animate` crate provides tweens, easing functions, keyframe animations, timelines, and presets for smooth UI motion. It lives behind the `animate` feature gate.

## Feature Gate

```toml
aurora_ui = { version = "0.1", features = ["software", "animate"] }
```

Or use the crate directly:

```toml
aurora_animate = "0.1"
```

## Animatable Trait

The foundation of the animation system. Any type that implements `Animatable` can be animated.

```rust
pub trait Animatable: Copy {
    fn lerp(&self, other: &Self, t: f32) -> Self;
}
```

Built-in implementations: `f32`, `Color`, `Point`, `Size`, `Rect`, `Edges`, `Corners`.

### Custom Types

```rust
use aurora_animate::Animatable;

#[derive(Clone, Copy)]
struct Opacity(f32);

impl Animatable for Opacity {
    fn lerp(&self, other: &Self, t: f32) -> Self {
        Opacity(self.0 + (other.0 - self.0) * t)
    }
}
```

## Tween

Interpolates between two values over a duration with an easing function. Uses the owned-self builder pattern.

```rust
use aurora_animate::{Tween, Easing, LoopMode};

let mut tween = Tween::new(0.0f32, 100.0)
    .duration(0.5)         // seconds
    .easing(Easing::QuadOut)
    .loop_mode(LoopMode::PingPongInfinite)
    .delay(0.2);           // wait before starting
```

### Builder Methods

| Method | Default | Description |
|---|---|---|
| `duration(seconds)` | `0.3` | Animation duration in seconds |
| `easing(easing)` | `Linear` | Easing function |
| `loop_mode(mode)` | `Once` | How the animation repeats |
| `delay(seconds)` | `0.0` | Delay before animation starts |

### Playback Methods

| Method | Description |
|---|---|
| `tick(dt)` | Advance by `dt` seconds (call each frame) |
| `value()` | Get the current interpolated value |
| `is_finished()` | Check if animation is complete |
| `progress()` | Raw progress 0.0–1.0 before easing |
| `reset()` | Reset to initial state |
| `reverse()` | Swap from/to and reset |

## Easing Functions

31 easing functions across 10 families. All are variants of the `Easing` enum.

| Family | In | Out | InOut |
|---|---|---|---|
| **Linear** | `Linear` | — | — |
| **Quad** | `QuadIn` | `QuadOut` | `QuadInOut` |
| **Cubic** | `CubicIn` | `CubicOut` | `CubicInOut` |
| **Quart** | `QuartIn` | `QuartOut` | `QuartInOut` |
| **Quint** | `QuintIn` | `QuintOut` | `QuintInOut` |
| **Sine** | `SineIn` | `SineOut` | `SineInOut` |
| **Expo** | `ExpoIn` | `ExpoOut` | `ExpoInOut` |
| **Circ** | `CircIn` | `CircOut` | `CircInOut` |
| **Back** | `BackIn` | `BackOut` | `BackInOut` |
| **Elastic** | `ElasticIn` | `ElasticOut` | `ElasticInOut` |
| **Bounce** | `BounceIn` | `BounceOut` | `BounceInOut` |

- **In** — starts slow, accelerates
- **Out** — starts fast, decelerates
- **InOut** — slow at both ends
- **Back/Elastic** — intentionally overshoot (values outside 0.0–1.0)
- **Bounce** — simulates bouncing off a surface

```rust
let eased = Easing::CubicInOut.apply(0.5); // returns eased progress
```

## Loop Modes

| Mode | Behavior |
|---|---|
| `Once` | Play once and stop |
| `Count(n)` | Repeat n times total |
| `Infinite` | Repeat forever |
| `PingPong` | Forward then backward, once |
| `PingPongCount(n)` | Ping-pong n full cycles |
| `PingPongInfinite` | Ping-pong forever |

```rust
use aurora_animate::LoopMode;

// Bounce back and forth 3 times
let tween = Tween::new(0.0f32, 100.0)
    .loop_mode(LoopMode::PingPongCount(3));
```

## Keyframes

Multi-stop animations with per-segment easing. Each keyframe has a normalized time (0.0–1.0), a value, and an easing function for the segment to the next keyframe.

```rust
use aurora_animate::{KeyframeAnimation, Keyframe, Easing};
use aurora_core::color::Color;

let mut anim = KeyframeAnimation::new(vec![
    Keyframe::new(0.0, Color::RED).easing(Easing::CubicInOut),
    Keyframe::new(0.3, Color::GREEN).easing(Easing::QuadOut),
    Keyframe::new(0.7, Color::BLUE).easing(Easing::SineInOut),
    Keyframe::new(1.0, Color::WHITE),
])
.duration(2.0)
.loop_mode(LoopMode::Infinite);
```

Keyframes are sorted by time automatically. At least 2 keyframes are required.

## Timeline

Sequences or overlaps multiple tweens of the same type with time offsets.

```rust
use aurora_animate::{Timeline, Tween, Easing};

let mut timeline = Timeline::new()
    .add(0.0, Tween::new(0.0f32, 100.0).duration(0.5).easing(Easing::QuadOut))
    .add(0.3, Tween::new(100.0f32, 200.0).duration(0.5).easing(Easing::CubicIn))
    .add(0.8, Tween::new(200.0f32, 50.0).duration(0.4));
```

| Method | Description |
|---|---|
| `add(offset, tween)` | Add a track at offset seconds |
| `tick(dt)` | Advance all tracks |
| `value()` | Value from the latest active track |
| `values()` | Values from all tracks |
| `is_finished()` | True when all tracks are done |
| `total_duration()` | Duration of the longest track chain |

For animating different types simultaneously, use separate `Timeline` instances and tick them with the same `dt`.

## Presets

Pre-configured animations with tuned defaults. Each returns a `Tween<T>` that can be further customized.

```rust
use aurora_animate::Preset;

let mut spring = Preset::spring(0.0f32, 100.0);
let mut shake = Preset::shake(0.0f32, 10.0);
let mut breathe = Preset::breathe(0.3f32, 1.0);
```

| Preset | Duration | Easing | Loop | Use Case |
|---|---|---|---|---|
| `spring` | 0.6s | ElasticOut | Once | Button press, element arrival |
| `bounce` | 0.8s | BounceOut | Once | Drop-in, notification |
| `smooth` | 0.25s | CubicInOut | Once | General UI transitions |
| `fade` | 0.3s | Linear | Once | Opacity changes |
| `slide` | 0.4s | QuadOut | Once | Panel/drawer open |
| `pop` | 0.4s | BackOut | Once | Toast appearance |
| `jiggle` | 0.5s | ElasticOut | PingPong | Attention grab |
| `shake` | 0.4s | SineInOut | PingPong x3 | Error indicator |
| `stretch` | 0.5s | BackInOut | Once | Squash & stretch |
| `pulse` | 0.6s | SineInOut | PingPong | Highlight |
| `breathe` | 1.5s | SineInOut | PingPong ∞ | Loading/idle |

## Time Management

Aurora Animate does not manage time internally — you provide delta time each frame using `std::time::Instant`.

```rust
use std::time::Instant;
use aurora_animate::{Tween, Easing};

let mut tween = Tween::new(0.0f32, 100.0)
    .duration(1.0)
    .easing(Easing::QuadOut);

let mut last_frame = Instant::now();

// In your render loop:
App::new()
    .run(move |window, _frame_info| {
        let now = Instant::now();
        let dt = now.duration_since(last_frame).as_secs_f32();
        last_frame = now;

        tween.tick(dt);
        let value = tween.value();
        // ... use value to position/color widgets
    });
```

## Full Example

```rust
use aurora_ui::prelude::*;
use std::time::Instant;

fn main() {
    App::new()
        .title("Animation Example")
        .size((800, 600))
        .run(|window, _frame_info| {
            window.root(animated_widget());
        })
        .expect("Failed to run app");
}

#[derive(Clone)]
struct State {
    color: Tween<Color>,
    position: Tween<f32>,
    last_frame: Instant,
    started: bool,
}

impl Default for State {
    fn default() -> Self {
        Self {
            color: Tween::new(Color::RED, Color::BLUE)
                .duration(2.0)
                .easing(Easing::CubicInOut)
                .loop_mode(LoopMode::PingPongInfinite),
            position: Preset::slide(0.0f32, 400.0),
            last_frame: Instant::now(),
            started: false,
        }
    }
}

fn animated_widget() -> impl Widget {
    Composite::new(State::default(), |state, set_state| {
        let now = Instant::now();
        let dt = if state.started {
            now.duration_since(state.last_frame).as_secs_f32()
        } else {
            0.0
        };

        set_state.clone().set(move |s| {
            s.last_frame = now;
            s.started = true;
            s.color.tick(dt);
            s.position.tick(dt);
        });

        Box::new(
            BoxWidget::new()
                .width(100)
                .height(100)
                .background_color(state.color.value())
                .corners(Corners::all(8.0))
                .padding(Edges::new(state.position.value(), 0.0, 0.0, 0.0)),
        )
    })
}
```
