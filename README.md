# HvK_Okla

**Tooling Engineer · R&D** — small systems, rendering experiments, and lightweight game prototypes. Mostly **Rust**, Python for prototyping and secondary work, with occasional JS/TS and Lua.

---

## Package

```toml
[package]
name = "HvK_Okla"
role = "Tooling Engineer"
focus = "R&D"
primary = "Rust"
description = """
Small systems, rendering experiments, and lightweight game prototypes.
Clean APIs, reproducible builds, prototypes that actually run.
"""
```

## Focus

```toml
[focus]
rust      = "systems programming, ECS, wgpu/Bevy experiments"
systems   = "bump/arena allocators, aligned buffers, zero-allocation loops"
rendering = "subsurface scattering (SSS), skin shading, shader experiments"
gamedev   = "small voxel/engine prototypes (Macroquad, Bevy)"
python    = "prototyping and occasional scientific tooling"
secondary = "JS/TS and Lua, used occasionally"
```

## Works

```toml
[works]
bevy_metaskin = { url = "https://github.com/HvKOkla/bevy_metaskin", desc = "Experimental SSS and skin rendering for Bevy. Auto GPU quality detection.", license = "Apache-2.0" }
bump-arena    = { url = "https://github.com/HvKOkla/bump-arena",    desc = "Aligned bump/arena allocator for per-frame temporary data. 64-byte aligned, O(1) reset, Miri-tested." }
voxbreak      = { url = "https://github.com/HvKOkla/voxbreak",      desc = "Minimalist voxel destruction sandbox in Rust.", status = "WIP" }
```

## Stack

```toml
[dependencies]
rust   = "*"
bevy   = { features = ["wgpu"] }
wgpu   = "*"
python = { optional = true }

[dev-dependencies]
github-actions = "*"

[secondary]
js-ts = { optional = true }
lua   = { optional = true }
```

## Contact

```toml
[contact]
bluesky = "https://bsky.app/profile/hvk-okla.bsky.social"
email   = "HvKOkla.dev@proton.me"
```

---

[Bluesky](https://bsky.app/profile/hvk-okla.bsky.social) · [Email](mailto:HvKOkla.dev@proton.me)
