+++
path = "2026/12/20/bevy-mmo-kit"
title = "Extracting a Bevy MMORPG client engine into reusable crates"
authors = ["朱传靖"]
aliases = []

[taxonomies]
tags = ["bevy", "crates.io"]
+++

We maintain the Rust client for *Jiang Hun Three Kingdoms*, a long-running 3D MMORPG. The
server is authoritative and written in .NET with Redis; the client talks to it over binary
WebSocket frames, and the same client sources produce a native desktop build and two separate
WebAssembly builds.

That last requirement is the one that shaped everything else. Bevy treats WebGPU and WebGL2 as
mutually exclusive compile-time features, so the web target compiles twice — once for each
backend — and the entry point picks one at runtime from what the browser reports. Textures ship
as two sets (ASTC 4×4 and BC7) and each build takes whichever the device actually supports.
Getting a single source tree to feed three different backend configurations is mostly a matter of
not letting backend-specific state leak out of the modules that need it.

Over time the client engine grew to roughly 60 modules. It was one crate, and it was becoming
unusable for anyone but us: there was no way to take the terrain code and use it without also
taking the game's scene format, the game's action tables, and the game's resource layout. So we
split it, and published the game-agnostic half.

## The classification rule

The interesting part was not the code, it was deciding where each type belonged. The rule we
settled on was that **a type belongs to exactly one crate**, and you decide by asking what the
type describes:

- **Spatial facts about the world** — heights, support surfaces under models, gate poses, river
  geometry, the walkable grid — belong to `bevy_mmo_terrain`.
- **Pixel formats, texture compression, keyframe interpolation** — belong to `bevy_mmo_core`.
- **Gameplay numbers, character identifiers, session messages** — are not published at all.

Everything else — resource paths, action tables, appearance lists, layout XML — comes in from the
caller as plain structs and traits. That boundary is what made the split possible at all: the
engine never had game data in it to begin with, so there was nothing to strip out.

Three types moved as a result of applying the rule:

- A river is a scene element, not a rendering effect, so `River` moved out of the water module
  into the terrain crate, where the rest of the scene geometry lives.
- Mipmap generation has nothing to do with terrain, so it moved out of the micro-surface module
  into core, next to the texture loading it serves.
- The camera markers that other modules look up by (`MainCamera`, `FocusTarget`) are shared by the
  post-processing and capture modules, so they ended up in the small camera crate that the
  navigation crate also depends on.

The result is ten crates: `core`, `terrain`, `avatar`, `fx`, `ui`, `audio`, `render`, `camera`,
`nav` and `net`.

## The part that bit us: shader paths

Bevy's `Material::fragment_shader()` is a static method. It cannot read instance data, so a
shader path cannot live on a material struct, and it cannot be a field of some settings resource
that the material happens to hold. A shader path has to be registered once, globally, at startup.

So each crate that owns shaders exposes a small `ShaderPaths` struct with a `configure()` /
`paths()` pair backed by a `OnceLock`, and every material asks for its path through that. It is
not elegant, but it is the only shape that fits the API. The crates also ship their WESL files as
embedded assets and expose a plugin that registers them, so a project can add one plugin and have
the defaults work, or call `configure()` before the first material is created and use its own
paths.

If you have written a Bevy material that needs a shader path, you have probably hit this and
worked around it by hardcoding a string. Putting it behind one registration point per crate is
what made the crates independently usable.

## The public repository is an artifact, not a fork

We did not maintain two copies of this code. The private repository holds the real source, and a
small export script generates the public crate tree from it: it copies the modules each crate
owns, rewrites cross-crate paths, renames the shader files to something neutral, rewrites
project-specific environment variables, and generates each `Cargo.toml`, README and shader-path
module.

The script has a `--check` mode that fails if the generated tree has drifted from the source, and
that runs in CI. The public repository is a build output that happens to be a git repository.

Two details of that setup are worth copying if you ever do the same thing. First, the script
rewrites `crate::` paths by asking a single question — "which crate owns this module?" — and it
refuses to guess when two crates have a module with the same name. Second, it keeps a table of
patches keyed by *(crate, module)* so that every difference between the private source and the
published source is visible in one place, rather than scattered through the tree.

## Dual-track releases

crates.io cannot take git dependencies, so the same source is published twice: against the latest
stable Bevy release on crates.io, and against Bevy `main` on a branch in the public repository.
The `main` track is what our own client uses, because we track Bevy upstream.

That arrangement surfaces API drift immediately, which is the point. The first time we built the
published crates against a stable Bevy, the auto-exposure histogram range field had been renamed
between the two versions; the export script now patches that name per Bevy version, and the patch
table records it. Nothing about the private source changes — only what the public tree says.

## Installing

```toml
[dependencies]
bevy_mmo_core = "0.1"
bevy_mmo_terrain = "0.1"
bevy_mmo_avatar = "0.2"
bevy_mmo_fx = "0.1"
bevy_mmo_ui = "0.1"
bevy_mmo_audio = "0.1"
bevy_mmo_camera = "0.1"
bevy_mmo_nav = "0.1"
bevy_mmo_render = "0.1"
bevy_mmo_net = "0.1"
```

`bevy_mmo_avatar` is the only one past 0.1 — it gained a shader module after the first release.

The crates are on [crates.io](https://crates.io/crates/bevy_mmo_terrain), and the repository —
including the `main` branch that tracks Bevy upstream — is at
[github.com/zhuchuanjing/bevy-mmo-kit](https://github.com/zhuchuanjing/bevy-mmo-kit). Everything is
licensed MIT OR Apache-2.0, the same dual license Bevy uses.

We are the developers of the game, so this is our own code rather than an independent
recommendation. Issues and pull requests are welcome, especially on the terrain layering, the
scenery batching, or the dual-backend setup — those are the parts we would most like to have
reviewed by people who do not know the original project.
