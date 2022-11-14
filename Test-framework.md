# Writing tests

Test cases are written as simple functions. A few macros are available to assist in creating test cases. Writing a test for example as `src/test_example.c`:

```c
#include "test_helpers.h"

void test_example(void)
{
	LOG("This is a test");
	ASSERT(1, "This check will pass");
	ASSERT(0, "This check will fail");
}
```

These macros also take variable arguments like `printf`.

(See Doxygen comments for `LOG` and `ASSERT` in [`src/test_helpers.h`](https://github.com/dramforever/riscv-hs-tests/blob/main/src/test_helpers.h).)

Adding the test cases require two parts: Adding it to `src/all_tests.c`:

```c
void test_example(void);
test_case all_test_cases[] = { ..., test_example };
```

And adding it to `Makefile` so that the `src/test_example.c` will be compiled and linked:

```makefile
objects += ... test_example.o
```

# Catching exceptions

Exceptions in the context of riscv-hs-tests are RISC-V ISA exceptions. Since test cases are plain functions, they cannot raise exceptions. Instead test cases that need to catch exceptions can use the task context framework. The base usage looks like this:

```c
struct riscv_regs regs;
struct riscv_status status;

gen_task(&regs, STACK(stack1), payload, 0);
run_task(&regs, &status, TASK_VS);
```

`regs` stores all the general purpose registers for the task. At `run_task` the general purpose registers are loaded from `regs` and switches to the specified privilege level. At an exception, an exception handler saves registers to `regs`, saves exception statuses to `status` and and returns to the test case.

`gen_task` is simple helper for calling a C function with a single argument.

(See Doxygen comments in [`src/context.h`](https://github.com/dramforever/riscv-hs-tests/blob/main/src/context.h).)


# Page table management

To test, A basic set of helpers are available for generating page tables:

```c
void reset_pt(void);
void init_gpt(void);   // hgatp
void init_spt(void);   // satp
void init_vspt(void);  // vsatp

void map_gpt(unsigned long va, addr_t pa, pte_t prot);
void map_spt(unsigned long va, addr_t pa, pte_t prot);
void map_vspt(unsigned long va, addr_t pa, pte_t prot);
```

`init_*` sets up an identity mapping for the entire test binary page table at the specified level. If more pages are needed, the `map_*` functions maps individual base pages with the specified starting virtual address and physical address, with `prot` as protection flags. `reset_pt` resets all the levels back to 'Bare' mode.

(See Doxygen comments in [`src/context.h`](https://github.com/dramforever/riscv-hs-tests/blob/main/src/context.h).)

