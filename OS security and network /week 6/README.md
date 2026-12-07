# Operating Systems Lab: Process Creation and Function Calls in C

**Subject:** ST5003CMD Operating Systems, Security, and Networks
**Submitted by:** Aashish Chaudhary (ID: 250169)
**Submitted to:** Siddhartha Neupane
**Institution:** Softwarica College of IT & E-commerce, in collaboration with Coventry University
**Environment:** Ubuntu (UTM), machine `yume`, user `azsuu`, directory `~/Desktop`
**Date:** 07 December 2026

---

## Overview

This lab explores how processes are created and managed in Linux using the `fork()` system call, and how functions work in C (with and without arguments and return values). Each program was written, compiled with `gcc`, and run on the Ubuntu terminal.

## Repository Contents

| File | Description |
|------|-------------|
| `fork_example.c` | Basic `fork()` demo: prints the PID before and after the fork |
| `function_call.c` | Function with no arguments and no return value |
| `function_args.c` | Functions with arguments and return values (`jode`, `ghataue`) |
| `two_forks.c` | Two consecutive `fork()` calls, showing 2² = 4 processes |
| `shared_var.c` | Parent and child modifying a variable: separate address spaces |

## Requirements

- Linux (Ubuntu recommended)
- `gcc`

```bash
sudo apt update && sudo apt install build-essential
```

## How to Compile and Run

Replace `<name>` with any of the file names above (without `.c`):

```bash
gcc <name>.c -o <name>
./<name>
```

Example:

```bash
gcc fork_example.c -o fork_example
./fork_example
```

---

## Programs and Results

### 1. Process Creation: `fork_example.c`

Prints the PID, calls `fork()`, then prints the PID again. `fork()` clones the calling process, so everything after it runs in both the parent and the child.

```
Before fork | My PID: 278
After fork  | My PID: 278
After fork  | My PID: 279
```

"Before fork" prints once; "After fork" prints twice (parent PID and child PID).

### 2. Function Call (no arguments, no return): `function_call.c`

`print_msg()` is `void` and takes no parameters. It is called twice from `main()`, showing that a function is written once and reused.

```
Hello from function!
Hello from function!
```

### 3. Function Call (with arguments and return): `function_args.c`

`jode(15, 10)` returns the sum and `ghataue(15, 10)` returns the difference. The results are stored in variables and printed from `main()`.

```
The sum is: 25
The difference is: 5
```

### 4. Process Creation

#### Part A: Two consecutive `fork()` calls (`two_forks.c`)

A `printf` of the PID and parent PID was added after the two forks so the processes are visible.

```
PID: 292 | Parent PID: 291
PID: 293 | Parent PID: 291
PID: 294 | Parent PID: 1
PID: 291 | Parent PID: 290
```

*PIDs differ on every run. The process with parent PID 1 is an orphan adopted by `init` after its parent exited first.*

- **Total processes:** with `n` sequential forks there are 2ⁿ processes. For `n = 2`, that is 2² = **4** (1 original + 3 new).
- **Process tree:**
  - `P0` (original) creates `C1` (first fork) and `C2` (second fork).
  - `C1` runs the second fork and creates `C3`.
  - `C2` and `C3` have no children.

```
        P0
       /  \
     C1    C2
     |
     C3
```

#### Part B: Parent and child with a variable (`shared_var.c`)

Requires `#include <sys/wait.h>` for `wait()`.

```
Child: 200
Parent: 100
```

| Question | Answer |
|----------|--------|
| What does the child print? | `Child: 200`. The child changes its own copy of `shared_var`. |
| What does the parent print? | `Parent: 100`. The parent waits for the child, then prints its own unchanged copy. |
| Why are they different? | `fork()` gives the child a copy of the parent's address space (copy-on-write). Despite its name, `shared_var` is **not** shared. The child's write triggers a private copy of that memory page. |

To actually share data between processes, use IPC mechanisms such as shared memory or pipes.

**Memory layout after `fork()` and the child's write:**

| Parent | Child (copy) |
|--------|--------------|
| `pid` = child's PID (> 0) | `pid` = 0 |
| Stack: `shared_var` = 100 | Stack: `shared_var` = 200 |
| Data / Heap | Data / Heap |
| Text (code) | Text (code) |

Each process has its own separate virtual address space.

---

## Key Concepts

- `fork()` duplicates the calling process, so code after it runs twice.
- Return value of `fork()`: `0` in the child, the child's PID in the parent, `-1` on failure.
- `n` sequential `fork()` calls produce 2ⁿ processes.
- Parent and child have independent memory (copy-on-write), so a change in one is not seen by the other.
- `wait()` makes the parent wait for the child to finish.
- Functions organise code into reusable parts, with or without arguments and return values.

## Learning Outcomes

- Understood how programs create and manage processes in Linux.
- Practised writing C functions with and without arguments and return values.
- Learned the 2ⁿ rule for sequential forks and the separation of parent and child address spaces.
- Improved practical skills with `gcc`, the Ubuntu terminal, process trees, and memory diagrams.
