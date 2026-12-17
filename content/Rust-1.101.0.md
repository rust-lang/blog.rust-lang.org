+++
path = "2026/12/24/Rust-1.101.0"
title = "Announcing Rust 1.101.0"
authors = ["The Rust Release Team"]
aliases = ["releases/1.101.0"]

[taxonomies]
tags = ["release"]
+++

The Rust team is happy to announce a new version of Rust, 1.101.0. Rust is a programming language empowering everyone to build reliable and efficient software.

If you have a previous version of Rust installed via `rustup`, you can get 1.101.0 with:

```console
$ rustup update stable
```

If you don't have it already, you can get [`rustup`](https://www.rust-lang.org/install.html) from the appropriate page on our website, and check out the [detailed release notes for 1.101.0](https://doc.rust-lang.org/stable/releases.html#version-11010-2026-12-24).

If you'd like to help us out by testing future releases, you might consider updating locally to use the beta channel (`rustup default beta`) or the nightly channel (`rustup default nightly`). Please [report](https://github.com/rust-lang/rust/issues/new/choose) any bugs you might come across!

## What's in 1.101.0 stable

### Configurable default compilation profiles in Cargo

Rust 1.101 adds the [`build.profile`] setting to choose the default profile for
most build commands, and [`install.profile`] for `cargo install`.

We are [exploring ways][rust-lang/cargo#15931] to make the `dev` profile faster
to build, such as generating less debuginfo by default. If you rely on a
debugger, you can set `build.profile` to `"debug"` in `.cargo/config.toml` to
keep full debugger support as we evolve the `dev` profile in future releases.

[rust-lang/cargo#15931]: https://github.com/rust-lang/cargo/issues/15931
[`build.profile`]: https://doc.rust-lang.org/stable/cargo/reference/config.html#buildprofile
[`install.profile`]: https://doc.rust-lang.org/stable/cargo/reference/config.html#installprofile

### Per-function configurable optimizations

Rust 1.101.0 stabilizes per-function controls on optimization strategy.
This attribute currently comes in three forms: `#[optimize(size)]`, `#[optimize(speed)]` and `#[optimize(none)]`.

In their current implementation, these attributes *only* affect optimized builds, and have no effect
if optimizations are disabled (i.e. on `-C opt-level=0`).

Like most optimization-related attributes and controls, these are hints to the
compiler, and any specific results are not guaranteed by the language. For example, 
a speed-optimized function may sometimes be smaller than the same function
marked for size optimization.

```rust
#[optimize(size)]
fn make_me_small() {
  // This function will be optimized to minimize code size, even if the program is optimized for speed.
  // Useful for rarely called functions in performance-sensitive programs.
}

#[optimize(speed)]
fn go_fast() {
  // This function will be optimized to maximize speed, even if the program is optimized for size.
  // Useful for very frequently called functions in otherwise size-constrained situations.
}

#[optimize(none)]
fn debug_me() {
  // This function will avoid most optimizations being applied.
  // Useful to ease debugging of individual functions without slowing down the rest of the program.
}
```

### Cargo `trim-paths` for better privacy and reproducibility

Nearly a decade after [the first request][rust-lang/rust#40552],
Cargo can now sanitize absolute paths in your build outputs.
These paths may leak details like your username or home directory,
and get in the way of reproducible builds.

Rust 1.101 stabilizes the [`trim-paths`] Cargo profile setting from [RFC 3127].
For example, to opt in for release builds:

```toml
[profile.release]
trim-paths = "object"
```

We are considering making `"object"` the default
for some built-in profiles in a future release.
If a debugger, profiler, crash reporter, or coverage tool
doesn't work well with trimmed paths,
please report in [this issue][rust-lang/cargo#17586].

See the [documentation][`trim-paths`] for other options, debugger support, and platform caveats.

[rust-lang/rust#40552]: https://github.com/rust-lang/rust/issues/40552
[rust-lang/cargo#17586]: https://github.com/rust-lang/cargo/issues/17586
[`trim-paths`]: https://doc.rust-lang.org/stable/cargo/reference/profiles.html#trim-paths
[RFC 3127]: https://rust-lang.github.io/rfcs/3127-trim-paths.html

### Cargo fetches with the `git` CLI by default

When fetching git dependencies, Cargo now uses the `git` CLI if it is
installed, and would fall back to the built-in git support if not. This means
fetches respect more of your git setup, such as SSH configuration and
authentication.

Cargo plans to require `git` for git fetches in a future release. If you run
into problems with this new default, you can temporarily switch back via
[`net.git-fetch-with-cli=false`], and please report in [this issue][rust-lang/cargo#17227].

[rust-lang/cargo#17227]: https://github.com/rust-lang/cargo/issues/17227
[`net.git-fetch-with-cli=false`]: https://doc.rust-lang.org/stable/cargo/reference/config.html#netgit-fetch-with-cli

### `Result::into_ok` and `Result::into_err`

Rust 1.101 stabilizes [`Result::into_ok`] and [`Result::into_err`], allowing panic-free extraction
of the contained value. This builds on Rust 1.100's stabilization of the never
type (`!`) which guarantees that the other variant is statically impossible.

Note that pattern matching also allows for this due to the other pattern being
known to be unreachable.

```rust
fn only_good_news() -> Result<String, !> {
    Ok("this is fine".into())
}

let s: String = only_good_news().into_ok();
let Ok(s) = only_good_news(); // also works
println!("{s}");
```

[`Result::into_ok`]: https://doc.rust-lang.org/stable/std/result/enum.Result.html#method.into_ok
[`Result::into_err`]: https://doc.rust-lang.org/stable/std/result/enum.Result.html#method.into_err

### Stabilized APIs

TODO

### Other changes

Check out everything that changed in [Rust](https://github.com/rust-lang/rust/releases/tag/1.101.0), [Cargo](https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html#cargo-1101-2026-12-24), and [Clippy](https://github.com/rust-lang/rust-clippy/blob/master/CHANGELOG.md#rust-1101).

## Contributors to 1.101.0

Many people came together to create Rust 1.101.0. We couldn't have done it without all of you. [Thanks!](https://thanks.rust-lang.org/rust/1.101.0/)
