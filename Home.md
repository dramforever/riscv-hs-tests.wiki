`riscv-hs-tests` is a RISC-V HS-mode test suite for the hypervisor extension. It mainly focuses on exception handling and virtual memory (two-stage translation). Running in HS-mode, it is able to test M-mode software, nested virtualization implementations and instruction emulation implementations of HS-mode hypervisor instructions, CSRs, etc.

Check out documentation for:

- [Test framework](Test_framework)
- [Test cases](Test_cases)
  - [Tests in QEMU](Tests_in_QEMU)