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
installed, and falls back to the built-in git support if not. This means
fetches respect more of your git setup, such as SSH configuration and
authentication.

Cargo plans to require `git` for git fetches in a future release. If you run
into problems with this new default, you can temporarily switch back via
[`net.git-fetch-with-cli=false`], and please report in [this issue][rust-lang/cargo#17227].

[rust-lang/cargo#17227]: https://github.com/rust-lang/cargo/issues/17227
[`net.git-fetch-with-cli=false`]: https://doc.rust-lang.org/stable/cargo/reference/config.html#netgit-fetch-with-cli

### `SyncView` wrapper

Rust's borrow checker helps prevent (among other things) data races by requiring references to be
either *unique* (`&mut T`) or *shared* (`&T`). Immutable references can be
copied any number of times, since the view of the data will always be
consistent if it doesn't change. Mutable references, on the other hand, require
uniqueness to ensure that only one thing can modify the data at a time.

However, this becomes a problem with certain types with *interior mutability*,
where mutation is allowed regardless of whether references are unique or not.
This isn't a problem for some single-threaded code, such as code using [`Cell`](https://doc.rust-lang.org/stable/std/cell/struct.Cell.html), where, among other things, only one
reference can actually modify the data at a time, but once you start running
code across multiple threads, you actually can modify the same data in
different places and observe different results. So, we have the unsafe `Sync`
trait for marking types which specifically prevent data races or other undefined behavior when accessed
through `&T` and used across threads.

Normally, sharing interior-mutable values across threads requires atomics or mutexes, but these
all have a runtime cost, and sometimes, we can genuinely avoid this cost. For
example, what if we just "disabled" access to the non-`Sync` fields unless we
actually had unique access? This is exactly what `SyncView` does:

```rust
use std::sync::SyncView;
use std::sync::mpsc::{self, Receiver};
use std::thread;

struct Inbox {
    name: &'static str,
    receiver: SyncView<Receiver<u32>>,
}

impl Inbox {
    fn name(&self) -> &'static str {
        self.name
    }

    fn recv(&mut self) -> u32 {
        self.receiver.as_mut().recv().unwrap()
    }
}
```

Here, we have an `Inbox` whose name can be read by multiple threads at once,
but whose actual messages cannot be read without a compile-time guarantee that
only one thread is accessing the `Inbox`. We can do this with `thread::scope`
to ensure that all the threads which had a reference to the inbox joined before
a new thread can actually read the messages:

```rust
let (sender, receiver) = mpsc::channel();
let mut inbox = Inbox { name: "jobs", receiver: SyncView::new(receiver) };
sender.send(42).unwrap();
drop(sender);

thread::scope(|scope| {
    let reader = scope.spawn(|| inbox.name());
    assert_eq!(inbox.name(), "jobs");
    assert_eq!(reader.join().unwrap(), "jobs");
});

let message = thread::spawn(move || inbox.recv()).join().unwrap();
assert_eq!(message, 42);
println!("Shared Inbox across threads, then moved it to a worker and received 42");
```

Here, no runtime cost is required to ensure that the messages are received from
only one thread, because the compiler proves this at compile time.

### Stabilized APIs

- [`String::into_chars`](https://doc.rust-lang.org/stable/std/string/struct.String.html#method.into_chars)
- [`string::IntoChars`](https://doc.rust-lang.org/stable/std/string/struct.IntoChars.html)
- [`Vec::try_remove`](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html#method.try_remove)
- [`vec::IntoIter`](https://doc.rust-lang.org/stable/std/vec/struct.IntoIter.html) is now explicitly nameable as a type with custom allocators
- [`vec::IntoIter::allocator`](https://doc.rust-lang.org/stable/std/vec/struct.IntoIter.html#method.allocator)
- [`<[T]>::split_once`](https://doc.rust-lang.org/stable/std/primitive.slice.html#method.split_once)
- [`<[T]>::rsplit_once`](https://doc.rust-lang.org/stable/std/primitive.slice.html#method.rsplit_once)
- [`<*const T>::try_cast_aligned`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.try_cast_aligned)
- [`<*mut T>::try_cast_aligned`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.try_cast_aligned-1)
- [`NonNull::try_cast_aligned`](https://doc.rust-lang.org/stable/std/ptr/struct.NonNull.html#method.try_cast_aligned)
- [`<*const T>::cast_slice`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.cast_slice)
- [`<*mut T>::cast_slice`](https://doc.rust-lang.org/stable/std/primitive.pointer.html#method.cast_slice-1)
- [`NonNull::cast_slice`](https://doc.rust-lang.org/stable/std/ptr/struct.NonNull.html#method.cast_slice)
- [`<uN>::funnel_shl`](https://doc.rust-lang.org/stable/std/primitive.usize.html#method.funnel_shl)
- [`<uN>::funnel_shr`](https://doc.rust-lang.org/stable/std/primitive.usize.html#method.funnel_shr)
- [`<uN>::unchecked_funnel_shl`](https://doc.rust-lang.org/stable/std/primitive.usize.html#method.unchecked_funnel_shl)
- [`<uN>::unchecked_funnel_shr`](https://doc.rust-lang.org/stable/std/primitive.usize.html#method.unchecked_funnel_shr)
- [`From<&NonZero<T>> for &T`](https://doc.rust-lang.org/stable/std/convert/trait.From.html#impl-From<%26NonZero<T>>-for-%26T)
- [`From<[NonZero<T>; N]> for [T; N]`](https://doc.rust-lang.org/stable/std/convert/trait.From.html#impl-From%3C%5BNonZero%3CT%3E;+N%5D%3E-for-%5BT;+N%5D)
- [`TryFrom<&T> for &NonZero<T>`](https://doc.rust-lang.org/stable/std/convert/trait.TryFrom.html#impl-TryFrom<%26i32>-for-%26NonZero<i32>)
- [`TryFrom<&[T]> for &[NonZero<T>]`](https://doc.rust-lang.org/stable/std/convert/trait.TryFrom.html#impl-TryFrom%3C%26%5BT%5D%3E-for-%26%5BNonZero%3CT%3E%5D)
- [`TryFrom<[T; N]> for [NonZero<T>; N]`](https://doc.rust-lang.org/stable/std/convert/trait.TryFrom.html#impl-TryFrom%3C%5BT;+N%5D%3E-for-%5BNonZero%3CT%3E;+N%5D)
- [`impl Default for NumBuffer`](https://doc.rust-lang.org/stable/std/fmt/struct.NumBuffer.html#impl-Default-for-NumBuffer%3CT%3E)
- [`ffi::c_str::Display`](https://doc.rust-lang.org/stable/std/ffi/c_str/struct.Display.html)
- [`ffi::CStr::display`](https://doc.rust-lang.org/stable/std/ffi/struct.CStr.html#method.display)
- [`fmt::DebugList::entry_with`](https://doc.rust-lang.org/stable/std/fmt/struct.DebugList.html#method.entry_with)
- [`fmt::DebugMap::key_with`](https://doc.rust-lang.org/stable/std/fmt/struct.DebugMap.html#method.key_with)
- [`fmt::DebugMap::value_with`](https://doc.rust-lang.org/stable/std/fmt/struct.DebugMap.html#method.value_with)
- [`fmt::DebugSet::entry_with`](https://doc.rust-lang.org/stable/std/fmt/struct.DebugSet.html#method.entry_with)
- [`fmt::DebugStruct::field_with`](https://doc.rust-lang.org/stable/std/fmt/struct.DebugStruct.html#method.field_with)
- [`fmt::DebugTuple::field_with`](https://doc.rust-lang.org/stable/std/fmt/struct.DebugTuple.html#method.field_with)
- [`sync::SyncView`](https://doc.rust-lang.org/stable/std/sync/struct.SyncView.html)
- [`os::windows::process::CommandExt::inherit_handles`](https://doc.rust-lang.org/stable/std/os/windows/process/trait.CommandExt.html#tymethod.inherit_handles)
- [`os::windows::process::ExitCodeExt`](https://doc.rust-lang.org/stable/std/os/windows/process/trait.ExitCodeExt.html)
- [`arch::loongarch64::lsx_*`](https://doc.rust-lang.org/stable/core/arch/loongarch64/index.html?search=loongarch64%3A%3Alsx_)
- [`arch::loongarch64::lasx_*`](https://doc.rust-lang.org/stable/core/arch/loongarch64/index.html?search=loongarch64%3A%3Alasx_)

These previously stable APIs are now stable in const contexts:

- [`BinaryHeap::len`](https://doc.rust-lang.org/stable/std/collections/struct.BinaryHeap.html#method.len)
- [`BinaryHeap::is_empty`](https://doc.rust-lang.org/stable/std/collections/struct.BinaryHeap.html#method.is_empty)
- [`BTreeMap::len`](https://doc.rust-lang.org/stable/std/collections/struct.BTreeMap.html#method.len)
- [`BTreeMap::is_empty`](https://doc.rust-lang.org/stable/std/collections/struct.BTreeMap.html#method.is_empty)
- [`BTreeSet::len`](https://doc.rust-lang.org/stable/std/collections/struct.BTreeSet.html#method.len)
- [`BTreeSet::is_empty`](https://doc.rust-lang.org/stable/std/collections/struct.BTreeSet.html#method.is_empty)
- [`LinkedList::len`](https://doc.rust-lang.org/stable/std/collections/struct.LinkedList.html#method.len)
- [`LinkedList::is_empty`](https://doc.rust-lang.org/stable/std/collections/struct.LinkedList.html#method.is_empty)
- [`VecDeque::len`](https://doc.rust-lang.org/stable/std/collections/struct.VecDeque.html#method.len)
- [`VecDeque::is_empty`](https://doc.rust-lang.org/stable/std/collections/struct.VecDeque.html#method.is_empty)

### Other changes

Check out everything that changed in [Rust](https://github.com/rust-lang/rust/releases/tag/1.101.0), [Cargo](https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html#cargo-1101-2026-12-24), and [Clippy](https://github.com/rust-lang/rust-clippy/blob/master/CHANGELOG.md#rust-1101).

## Contributors to 1.101.0

Many people came together to create Rust 1.101.0. We couldn't have done it without all of you. [Thanks!](https://thanks.rust-lang.org/rust/1.101.0/)
