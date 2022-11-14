# `test_illegal` [(link)](https://github.com/dramforever/riscv-hs-tests/blob/main/src/test_illegal.c)

M-mode software may handle illegal instruction exceptions, which may entail software generated exceptions. Since exceptions going to different privilege levels have different status CSRs, software needs to fill in the details themselves, which needs special handling when the hypervisor extension exists.

# `test_mapping` [(link)](https://github.com/dramforever/riscv-hs-tests/blob/main/src/test_mapping.c)

Some basic tests for two-stage translation, for successful cases and page fault cases.

# `test_misaligned` [(link)](https://github.com/dramforever/riscv-hs-tests/blob/main/src/test_misaligned.c)

Misaligned accesses may be emulated by M-mode software, and misaligned accesses that raise exceptions have extra details with regards to setting `{s,m}tval`, `htval` and `mtval2`, and setting `{m,h}tinst`. Test if these are handled correctly.