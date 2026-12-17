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

### Cargo supports override for build and install profiles

Cargo defaults to using the `debug` profile for `cargo build` and `release`
profile for `cargo install`. In future releases, Cargo expects to add a [new profile] to speed up builds
for users who don't use a debugger by avoiding generating debuginfo.

In 1.101, Cargo supports setting the default profile via [`build.profile`] and
[`install.profile`] in `.cargo/config.toml`. This will allow users to configure a global default.

[new profile]: https://github.com/rust-lang/cargo/issues/15931
[`build.profile`]: (https://doc.rust-lang.org/cargo/reference/config.html#buildprofile).
[`install.profile`]: (https://doc.rust-lang.org/cargo/reference/config.html#installprofile).

### Cargo profiles support trimming paths

Users may want to remove the working directory path from their compiled
artifacts for improved build determinism or to avoid leaking details about
their local environment.

Cargo supports configuring [`trim-paths`] on profiles:

* none: disables path sanitization.
* object: sanitizes paths embedded in compiled executables and libraries.
  Useful for improving artifact reproducibility with less impact on local
  development.
* all: sanitizes paths in all supported locations. Useful for hermetic or
  remote builds that need artifacts and diagnostics to be independent of the
  build environment.

[`trim-paths`]: https://doc.rust-lang.org/nightly/cargo/reference/profiles.html#trim-paths

### Cargo will prefer to use `git` CLI over libgit2

Cargo now prefers using the `git` CLI, if installed, over the built-in libgit2.
Historically, Cargo has defaulted to using the built-in libgit2, but has found
that users are often confused over differences in behavior between their
installed `git` and the behavior of Cargo.

Users that experience problems as a result of this change can opt back into
libgit2 by setting [`net.git-fetch-with-cli`] to false.

[`net.git-fetch-with-cli`]: https://doc.rust-lang.org/stable/cargo/reference/config.html#netgit-fetch-with-cli

### `Result::into_ok` and `Result::into_err`

Rust 1.101 stabilizes `into_ok` and `into_err`, allowing panic-free extraction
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

### Stabilized APIs

TODO

### Other changes

Check out everything that changed in [Rust](https://github.com/rust-lang/rust/releases/tag/1.101.0), [Cargo](https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html#cargo-1101-2026-12-24), and [Clippy](https://github.com/rust-lang/rust-clippy/blob/master/CHANGELOG.md#rust-1101).

## Contributors to 1.101.0

Many people came together to create Rust 1.101.0. We couldn't have done it without all of you. [Thanks!](https://thanks.rust-lang.org/rust/1.101.0/)
