---
id: 182
title: Names in the native engine that may come from Epic's source
status: resolved
symptom: the package and asset readers name fields they skip, or cannot tell apart from the data, with no evidence noted beside them
tags: engine,provenance
state_items: S022
created: 2026-12-23
updated: 2026-12-23
---

Closed 2026-12-23 as not needed: the user's rule is that Epic's Unreal Engine 3 code never reaches a public repository, and a name
alone is not Epic's code. The list below is kept for whoever wants the evidence noted.

This list was made from the names and the evidence beside them, checked against the
strings of `default.xex` and the name tables of the disc's `Core`, `Engine`, `GameFramework` and `WarfareGame` packages. The source
was not opened to compare.

## The source was looked at once, for certain

`8fdb122` (2026-09-24) noted the version of "the UE3 source checkout provided for development" and what one of its modules is. The
note is no longer in the docs; it is in the public history. The native engine began after it. Its commits say that the layouts were
measured on the disc, and the disc-wide census supports that for the sizes. It does not explain these names.

## Without evidence

| file (`runtime/engine/`) | names |
|---|---|
| `mesh/static_mesh.cpp` | skipped: wireframe indices, edges, shadow double-sided flags, "the collision setting before the last edit", source triangles |
| `mesh/skeletal_mesh.cpp` | skipped: shadow volume indices, bones any chunk uses, shadow triangle double-sided flags, source points; `SkinChunk`'s rigid and soft vertices, bone map |
| `bsp/bsp_model.cpp` | skipped: BSP links, front and back zone, leaves, brush poly, shadow-map scale; the surface array saved "with its owning model" |
| `bsp/model_component.cpp` | skipped: zone, component index, light GUIDs |
| `object/serialized_object.h` | `StateFrame`: probe mask, latent action, state node, code offset; template owner class |
| `object/bulk_data.h` | the meaning of flag `0x20`, "unused" |
| `package/package_summary.h`, `object_tables.h` | generations, net object counts, cooker version, export flags, package GUID |

Some of these are common knowledge among modding tools for the engine, and some may have been worked out from the bytes. No note says which.

## Found in the game's files, so not in question

Class and property names (`ModelComponent`, `PolyFlags`, `ZoneMask`, `RequiredBones`, `NetIndex`, `LightMap2D`, `TArray`,
`ULocalPlayer`, `NavigationPointList`, ...), and the flag names `HasStack` and `ClassDefaultObject`.

## If it is taken up

For each row: note the evidence (what in the data or in a published document shows it), or call the bytes unread and give their size
only. `kGEngineAddress` is already `kEngineAddress`; the symbol map's names are gears1-decomp
[issue 1](../../extern/gears1-decomp/docs/issues/0001-names-without-evidence-in-the-game.md).
