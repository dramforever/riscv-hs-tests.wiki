# `test_illegal`

QEMU 7.1.0 with OpenSBI 1.0:

```plain
test_illegal: Illegal instruction in VS-mode, 0xc0001073 { csrrw x0, cycle, x0 }
[  OK  ] scause = "Illegal instruction"
[  OK  ] stval = One of { 0xc0100073, 0 }
[  OK  ] htval = 0
[  OK  ] sstatus.SPP = 1
[  OK  ] sstatus.SPV = 1
[  OK  ] hstatus.SPVP = 1
[ FAIL ] hstatus.GVA = 0
```

Caused by an OpenSBI bug, fixed since [`a69eb6c`](https://github.com/riscv-software-src/opensbi/commit/a69eb6cc65a16f26455bfb5b7cab768ac891bc1d), on mailing list https://lists.infradead.org/pipermail/opensbi/2022-August/003161.html

# `test_mapping`

QEMU 7.1.0 with OpenSBI 1.0:

```plain
Running test 2/3
test_mapping: Testing two-stage address translation
test_mapping: Testing with hgatp bare, vsatp bare
[  OK  ] scause == "Breakpoint" (Success)
test_mapping: Testing with hgatp sv39x4, vsatp bare
[  OK  ] scause == "Breakpoint" (Success)
test_mapping: Testing with hgatp sv39x4, vsatp sv39
[  OK  ] scause == "Breakpoint" (Success)
test_mapping: Testing load, hgatp and vsatp both missing
[  OK  ] scause == "Load guest-page fault"
[  OK  ] stval = 0xff018 (GVA of load)
[  OK  ] htval = 0
test_mapping: Testing load, hgatp missing, vsatp mapped
[  OK  ] scause == "Load guest-page fault"
[  OK  ] stval = 0xff018 (GVA of load)
[  OK  ] htval = One of { (0x1ff018 >> 2) (GPA of load >> 2), 0 }
test_mapping: Testing load, hgatp and vsatp both mapped
[  OK  ] scause == "Breakpoint" (Success)
[  OK  ] a0 == 0xabcdef (Loaded data)
```

# `test_misaligned`

QEMU 7.1.0 with OpenSBI 1.0:

```
test_misaligned: Testing misalignments
test_misaligned: Testing with misaligned load
test_misaligned: Misaligned load succeeded
test_misaligned: Testing with misaligned load with guest-page fault
[  OK  ] scause == "Load guest-page fault"
[  OK  ] stval = 0x200000 (Faulting page GVA of load)
[  OK  ] htval = One of { (0x200000 >> 2) (Faulting page GPA of load >> 2), 0 }
[  OK  ] hstatus.GVA = 1
test_misaligned: Testing with misaligned AMO
test_misaligned: Misaligned AMO failed
[ FAIL ] scause == "Misaligned store/AMO"
[  OK  ] stval = 0x1ff003 (GVA of AMO)
test_misaligned: Testing with misaligned AMO with guest-page fault
[ FAIL ] scause == "Misaligned store/AMO"
[  OK  ] stval = 0x1ffffd (GVA of AMO)
[ FAIL ] hstatus.GVA = 1
```

QEMU support misaligned regular memory accesses but doesn't support AMO. 

`hstatus.GVA`: OpenSBI bug, fixed since [`46e744a`](https://github.com/riscv-software-src/opensbi/commit/46e744ab6736c0d14a1a1609d9dda3b802c164fe)

QEMU also has a bug for raising the wrong cause for misaligned AMOs: https://gitlab.com/qemu-project/qemu/-/issues/594