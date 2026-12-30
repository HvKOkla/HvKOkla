Voici la version sans la mention **R&D**, en gardant le ton mature et enthousiaste :

```markdown
# HvK_Okla

**Technical Artist · Look-dev / Shader** — materials, lighting, and real-time rendering experiments. Mostly **Rust**, Python for prototyping, with occasional JS/TS and Lua.

---

## Package

```toml
[package]
name = "HvK_Okla"
role = "Technical Artist (Look-dev / Shader)"
focus = "Look-dev & Shaders"
primary = "Rust"
description = """
Look-dev and shader work focused on materials, lighting, and skin/SSS rendering.
Clean APIs, reproducible builds, and prototypes that actually run.
"""
```

## Focus

```toml
[focus]
lookdev   = "materials, lighting, mood, skin and SSS rendering"
shaders   = "WGSL/GLSL experiments, PBR, post-processing"
rendering = "small real-time scenes, wgpu/Bevy experiments"
systems   = "ECS, bump/arena allocators, zero-allocation loops"
gamedev   = "lightweight voxel/engine prototypes (Macroquad, Bevy)"
python    = "prototyping and occasional scientific tooling"
secondary = "JS/TS and Lua, used occasionally"
```

## Works

```toml
[works]
bevy_metaskin = { url = "https://github.com/HvKOkla/bevy_metaskin", desc = "Experimental SSS and skin rendering for Bevy, with automatic GPU quality detection.", license = "Apache-2.0" }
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
```
