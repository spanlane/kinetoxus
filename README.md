<p align="center">
  <img src="https://raw.githubusercontent.com/techton7/kinetoxus/main/assets/icon.svg" alt="kinetoxus logo" width="160" height="160" />
</p>

<h1 align="center">kinetoxus</h1>

<p align="center">
  <strong>Pure Rust, high-performance physics &amp; timeline motion platform for Dioxus (DOM &amp; WGPU).</strong>
</p>

<p align="center">
  <a href="https://crates.io/crates/kinetoxus"><img src="https://img.shields.io/crates/v/kinetoxus.svg" alt="Crates.io" /></a>
  <a href="https://docs.rs/kinetoxus"><img src="https://docs.rs/kinetoxus/badge.svg" alt="docs.rs" /></a>
  <a href="https://github.com/techton7/kinetoxus/blob/main/LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg" alt="License" /></a>
</p>

---

**Kinetoxus** is a pure Rust motion facade and multi-target animation platform built for the [Dioxus](https://dioxuslabs.com) ecosystem. Built on top of [`kinetocore`](https://github.com/techton7/kinetocore), it provides component-scoped Dioxus hooks for tweens, analytical springs, multi-track timelines, and gesture continuations across DOM and WGPU targets.

With **zero JavaScript animation dependencies**, `kinetoxus` shares frame timing via [`oxidase`](https://github.com/techton7/oxidase) across Web (`wasm32`) and native/headless environments.

## Features

- **Component-Scoped Hooks (`hooks`)**:
  - `use_motion()`: Motion controller (`Motion`) supporting `set`, `from_to`, `to`, `from`, and automatic unmount cancellation.
  - `use_spring()`: Analytical damped harmonic oscillator springs (`SpringHandle`) with $C^1$ velocity-preserving mid-flight retargeting and exact settle clamping.
  - `use_timeline()`: Multi-track timeline choreography (`TimelineController`, `TimelineHookBuilder`, `TargetBinding`) backed by `kinetocore::timeline`.
  - `use_gesture_continuation()`: Pointer/drag gesture velocity tracking (`GestureTracker`, `TrackerConfig`, `VelocityWeighting`) and physics handoff (`GestureContinuationConfig`, `GestureContinuationController`, `GesturePhase`).
- **Dual Target Substrate (`target`)**:
  - `SignalTarget<T>`: Bridges animations directly to reactive Dioxus `Signal<T>` values with lazy current-value sampling.
  - `HandleTarget<T>`: Interior-mutable non-signal target adapter (including `Transform2D`) for high-frequency updates without VDOM signal churn.
- **Shared Frame Ownership (`oxidase::frame`)**:
  - **Web (`wasm32`)**: Driven by browser `requestAnimationFrame`.
  - **Non-WASM / Desktop**: Supports hosted native frame driving via the `native` feature as well as deterministic manual stepping (`Motion::tick`, `oxidase::frame::tick`) for headless tests.

## Cargo Features

| Feature | Default | Description |
|---|---|---|
| `default` | `[]` | Web (`wasm32`) and headless/manual-ticking support with no native runtime dependency. |
| `native` | No | Enables `oxidase/native` for hosted desktop VSync frame driving. |

## Quick Start

Add `kinetoxus` (and `kinetocore` when referencing core primitives directly) to your `Cargo.toml`:

```toml
[dependencies]
dioxus = { version = "0.8.0-alpha.4", features = ["web"] }
kinetocore = "0.3"
kinetoxus = "0.2"
```

```rust
use std::time::Duration;
use dioxus::prelude::*;
use kinetoxus::prelude::*;

#[component]
pub fn AnimatedButton() -> Element {
    let scale = use_signal(|| 1.0_f32);
    let motion = use_motion();

    let m_bounce = motion.clone();
    let m_reset = motion;

    rsx! {
        div {
            style: "transform: scale({scale});",
            button {
                onclick: move |_| {
                    m_bounce
                        .from_to(scale, 0.8_f32, 1.0_f32, Duration::from_millis(350))
                        .ease(Ease::BounceOut);
                },
                "Bounce"
            }
            button {
                onclick: move |_| {
                    m_reset.set(scale, 1.0_f32);
                },
                "Reset"
            }
        }
    }
}
```

## Ecosystem

- [`kinetocore`](https://github.com/techton7/kinetocore): Pure Rust, framework-agnostic physics and multi-track timeline engine.
- [`oxidase`](https://github.com/techton7/oxidase): Cross-platform Dioxus runtime utilities and shared frame scheduler.

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](https://github.com/techton7/kinetoxus/blob/main/LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT License ([LICENSE-MIT](https://github.com/techton7/kinetoxus/blob/main/LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.
