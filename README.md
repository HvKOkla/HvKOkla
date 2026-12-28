# HvK_Okla — profile manifest

[package]
name = "HvK_Okla"
role = "Tooling Engineer"
focus = "R&D"
primary = "Rust"
description = """
Small systems, rendering experiments, and lightweight game prototypes.
Clean APIs, reproducible builds, prototypes that actually run.
"""

[focus]
rust = "systems programming, ECS, wgpu/Bevy experiments"
systems = "bump/arena allocators, aligned buffers, zero-allocation loops"
rendering = "subsurface scattering (SSS), skin shading, shader experiments"
gamedev = "small voxel/engine prototypes (Macroquad, Bevy)"
python = "scripting and occasional scientific tooling"

[works]
bevy_metaskin = { url = "https://github.com/HvKOkla/bevy_metaskin", desc = "Experimental SSS and skin rendering for Bevy. Auto GPU quality detection.", license = "Apache-2.0" }
bump-arena    = { url = "https://github.com/HvKOkla/bump-arena",    desc = "Aligned bump/arena allocator for per-frame temporary data. 64-byte aligned, O(1) reset, Miri-tested." }
voxbreak      = { url = "https://github.com/HvKOkla/voxbreak",      desc = "Minimalist voxel destruction sandbox in Rust.", status = "WIP" }

[dependencies]
rust = "*"
bevy = { features = ["wgpu"] }
wgpu = "*"
python = { optional = true }

[dev-dependencies]
github-actions = "*"

[contact]
bluesky = "https://bsky.app/profile/hvk-okla.bsky.social"
email = "HvKOkla.dev@proton.me"
