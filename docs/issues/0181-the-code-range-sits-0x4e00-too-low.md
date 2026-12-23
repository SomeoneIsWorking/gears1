---
id: 181
title: The image's code range sits 0x4E00 too low
status: open
symptom: the runtime takes 0x8216B200..0x82AF2C00 as the title's code; the code is 0x82170000..0x82AF7A00, so the last 0x4E00 bytes (Bink) are outside it and 0x4E00 bytes of data are inside
tags: x360port,image
state_items: S001,S006
created: 2026-12-23
updated: 2026-12-23
---

`x360port`'s `DescribeLoadedPeImage` places each section at image base + `PointerToRawData`. The image in
a XEX is already laid out by `VirtualAddress` (evidence:
[gears1-decomp `docs/notes/image.md`](../../extern/gears1-decomp/docs/notes/image.md)), so the section bases and the
code range it reports are wrong from `.text` on. The bytes are right, because the image is copied flat.

The range feeds `Runtime`'s Xenia module range and its write invalidation. No fault seen in play has been
traced to it.

The fix is in `x360port`: read `VirtualAddress` there, and correct its synthetic image and the comments that say the
opposite (`include/x360port/pe_image.hpp`, `docs/project-state.md`, `tests/contract_tests.cpp`). Here,
`tests/test_gears1_guest_image.cpp` expects `0x8216B200` and `test_gears1_runtime.cpp` builds the same synthetic image;
both change with the pin.
