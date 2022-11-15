`riscv-hs-tests` is a RISC-V HS-mode test suite for the hypervisor extension. It mainly focuses on exception handling and virtual memory (two-stage translation). Running in HS-mode, it is able to test M-mode software, nested virtualization implementations and instruction emulation implementations of HS-mode hypervisor instructions, CSRs, etc.

Check out documentation for:

- [Source Doxygen documentation](https://dramforever.github.io/riscv-hs-tests/files.html)
- [Test framework](Test-framework)
- [Test cases](Test-cases)
  - [Tests in QEMU](Tests-in-QEMU)