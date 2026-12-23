---
id: 1
title: A decomp for this build, and guest addresses from its symbol map
status: in-progress
state_items: S001,S004,S005
created: 2026-12-23
---

The user asked on 2026-12-23 that every port stand on a decomp of its exact build, with the reverse
engineering kept there and not in the port, before other work on the title goes on.

## Goal

[gears1-decomp](../../extern/gears1-decomp/README.md) holds what is known of the game. The port reads every guest
address and field offset from constants generated from `extern/gears1-decomp/config/`, never a hand copy.

## Stages

1. **The split** (done 2026-12-23): gears1-decomp is public and pinned; the frontier, the Direct3D notes and the prior
   art moved there and left pointers.
2. **Generated constants.** Pin `github.com/SomeoneIsWorking/symbol-constants` at
   `3c19601628f6f4a6293016c6e0721fb8dc85b5eb` the way `CMakeLists.txt` pins `x360port`, and add

   ```cmake
   include("${SYMBOL_CONSTANTS_DIR}/cmake/symbol_constants.cmake")
   symbol_constants(gears1_symbols IMAGES "${CMAKE_SOURCE_DIR}/extern/gears1-decomp/config/images.toml"
                    NAMESPACE gears::symbols)
   ```

   Consumers link `gears1_symbols` and read `gears::symbols::gears1::Name`. The generator already accepts the map.
   `.github/workflows/dynarec-boundary.yml` checks the new dependency out as it does the others.
3. **Named addresses**, in this order, each taking the map's name
   ([the differences](../../extern/gears1-decomp/docs/our-names.md)):
   1. `runtime/titles/gears1/audio_mix.h`: `AudioMix`
   2. `guest_chain.h`: `g_Engine`; `navigation_probe.h`: the four vtables
   3. `bugcheck_policy.cpp`: `doexit_BugCheckReturn`; `gpu_diagnostics_profile.cpp`: `g_VdGlobalDevice`
   4. `tests/`: `test_gears1_real_leaf.cpp`, `test_gears1_dynarec_boundary.cpp`, `test_bugcheck_policy.cpp`,
      `test_gpu_diagnostics_profile.cpp`
   5. `tools/ghidra_scripts/`: the three save/restore ranges, read from the symbol file
4. **Layouts**, from `config/layouts/gears1.txt`:
   1. `guest_chain.h`, `player_probe.h`, `navigation_probe.h`
   2. `gpu_ticket_wait_state.cpp`, `gpu_diagnostics_profile.cpp`
   3. `color_write_gamma_state.h`, `shader_setter_state.h`, `shader_binding_capture.cpp`, `rhi_*`; the shader object's
      own fields (`+0x14`, `+0x28`, `+0x368` and the patch record's) go into the layouts first

Addresses inside comments become the function's name in the same steps. Until a step reaches a file, a new address
still goes to the symbol map first.

## Done when

No guest address or field offset of the title is a literal in `runtime/`, `tests/` or `tools/` outside generated code
(synthetic test images keep their own), and the CTest suite and `tools/combat_route.py` still pass.
