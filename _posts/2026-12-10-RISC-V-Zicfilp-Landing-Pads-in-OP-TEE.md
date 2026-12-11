---
layout: post
title: "RISC-V: Zicfilp Landing Pads for the OP-TEE Core and Trusted Applications"
description: "How OP-TEE enables forward-edge control-flow integrity per hart, identifies guarded RISC-V trusted applications, and tests their behavior across context switches."
---
# Overview

As part of the RISE project RP022 I proposed adding hardware-assisted
forward-edge Control Flow Integrity (CFI) to OP-TEE on RISC-V. OP-TEE has
already implemented Arm’s Branch Target Identification (BTI) to restrict
the target of indirect branches and jumps. The RISC-V Zicfilp extension
provides a similar capability in the secure world and I've already described
the design of this in the
[initial proposal announcement](https://lnkd.in/p/gNZrpjWM).

Take for example a function pointer inside a trusted application (TA). If
there's a memory corruption issue then the value of that function pointer could
be compromised prior to the function being called. With Zicfilp enforcement
enabled, an indirect call through that pointer must land on an `lpad`
instruction. Otherwise, the processor raises a software-check exception. This
provides protection on the forward-edge control flow during a function call.
Protection of return addresses (the backward-edge validation) is provided by the
RISC-V Zicfiss shadow stack extension, which is outside the scope of the current
work.

[Milestone 6](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/milestone6)
implements the
[Milestone 5 design](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/milestone5)
using unlabeled landing pads. Separate build options control landing-pad
instrumentation for the S-mode core and user-mode TAs, using either GCC or
LLVM/Clang. At runtime, OP-TEE requests landing-pad enforcement from
OpenSBI on each hart only when the core itself is built with Zicfilp.

## Deliverable and upstream status

The work has been delivered. The implementation and test series are both
open for upstream review. The
[OP-TEE OS series (#8328)](https://github.com/OP-TEE/optee_os/pull/8328)
builds on Marouene Boubakri's earlier user-mode TA work. It includes:
  - OP-TEE core instrumentation and compiler/build integration; assembly audit
  - Runtime core enablement and SBI FWFT LANDING_PAD integration with OpenSBI
  - TA instrumentation, validating GCC and LLVM/LLD paths; propagating through
  the TA development kit
  - Fault handling

The companion
[OP-TEE test series (#864)](https://github.com/OP-TEE/optee_test/pull/864)
adds regression test 1049 for landing pad, with coverage on positive, negative,
compatibility, and corner cases.

[An OpenSBI change](https://gitlab.com/riseproject/riscv-optee/opensbi/-/tree/rp022-m6)
preserves each domain’s CFI configuration across domain switches, restoring the
target domain’s `menvcfg.LPE` and `menvcfg.SSE` bits before restoring its `senvcfg`.

# How a landing pad is enforced

Consider a call via a function pointer. With Zicfilp enforcement in place
the processor will record that it expects a landing pad at the destination.
The compiler will place an `lpad` instruction at the entry to an address-taken
function and at any eligible indirect jump targets. If the target doesn't
have the expected instruction the processor will generate a software check
exception. A function which is only reachable via direct calls or direct jumps
doesn't need a pad for that reason.

My work uses **unlabeled** landing pads (`lpad 0`). This verifies that
execution reaches a marked indirect target, but it doesn't verify that the
function pointer refers to the function the application was expecting.

## Enabling the S-mode core

`CFG_CORE_ZICFILP=y` forces compiler instrumentation of the core. With this
enabled RISC-V assembly macros for function entry will emit `lpad 0`. At boot
time an OP-TEE core built with `CFG_CORE_ZICFILP=y` uses the SBI Firmware
Features Extension (FWFT) to enable `SBI_FWFT_LANDING_PAD` on each hart that
runs OP-TEE. It then reads back the feature value to verify that enforcement is
enabled. If `CFG_TA_ZICFILP` is also enabled, OP-TEE sets `senvcfg.LPE`, reads
it back to check that the bit is writable, and then clears it. If the
enforcement cannot be enabled on a hart the configured core will panic as
expected.

On a trap into S-mode, the hart saves the expected landing-pad state in
`sstatus.SPELP` when Zicfilp is enabled. A resumed thread recovers `SPELP`
from its saved `sstatus`. When OP-TEE constructs a new exception-return context,
it clears `SPELP` so the new context starts without a pending landing-pad check.

## Loading guarded and unmarked TAs

`CFG_TA_ZICFILP` is exported via the TA development kit. The build provides
the C and assembly flags for the loader (`ldelf`) and TA libraries. A protected
ELF will advertise its landing-pad support in a RISC-V GNU property note. The
series also puts the note out for LLVM builds so the loader sees the same
evidence regardless of which toolchain is used.

With RISC-V CFI enabled `ldelf` reads `PT_GNU_PROPERTY` to determine how to
load the image. An unmarked TA can still run without landing-pad enforcement
(the loader will issue a warning that landing-pad enforcement is disabled for
that TA). A guarded TA however cannot load an unmarked shared library. That
enables existing apps to run without the policy of one that has protection
being silently eroded.

# Validation on QEMU

The work has been validated on QEMU RV64 **10.1.93** with GCC **15.3.0**
and GNU Binutils **2.45.1**, and with LLVM/Clang and LLD **22.1.8**. The
[RISE buildroot branch](https://gitlab.com/riseproject/riscv-optee/buildroot/-/tree/rp022-m6)
has configurations for both of these. For example, to build the LLVM variant:

```bash
git clone -b rp022-m6 https://gitlab.com/riseproject/riscv-optee/buildroot.git
cd buildroot
make qemu_riscv64_virt_optee_llvm_defconfig
make -j"$(nproc)" CMAKE_POLICY_VERSION_MINIMUM=3.5
```

For GCC, replace `qemu_riscv64_virt_optee_llvm_defconfig` with
`qemu_riscv64_virt_optee_defconfig`.

## Standalone Zicfilp test with the built toolchain and QEMU

From the buildroot directory run the standalone test for the toolchain you
built. That tests the ELF properties on both test binaries.

### LLVM/Clang

```bash
TOOLCHAIN=llvm ./board/qemu/riscv64-virt-optee/zicfilp-test/run.sh
```

The LLVM run also tests LLD's property merge when one of the inputs is unmarked.
Expected output:

```text
PASS: lpad-success has GNU_PROPERTY_RISCV_FEATURE_1_AND (CFI_LP_UNLABELED)
PASS: non-lpad-trap has GNU_PROPERTY_RISCV_FEATURE_1_AND (CFI_LP_UNLABELED)
PASS: LLD AND merge clears CFI_LP_UNLABELED for an unmarked input
PASS: indirect call reached LPAD
PASS: non-LPAD indirect target raised software-check exception (mcause=18, mtval=2)
Zicfilp standalone test (llvm): PASS
```

### GCC

```bash
TOOLCHAIN=gcc ./board/qemu/riscv64-virt-optee/zicfilp-test/run.sh
```

Expected output:

```text
PASS: lpad-success has GNU_PROPERTY_RISCV_FEATURE_1_AND (CFI_LP_UNLABELED)
PASS: non-lpad-trap has GNU_PROPERTY_RISCV_FEATURE_1_AND (CFI_LP_UNLABELED)
PASS: indirect call reached LPAD
PASS: non-LPAD indirect target raised software-check exception (mcause=18, mtval=2)
Zicfilp standalone test (gcc): PASS
```

For GCC, check each object in the selected `libgcc.a` for the unlabeled
landing-pad property. The final command will print `PASS: libgcc property` if
the archive passes the check.

```bash
LIBGCC=$(output/host/bin/riscv64-buildroot-linux-gnu-gcc -print-libgcc-file-name)
support/scripts/check-riscv-zicfilp-runtime.sh \
  "$PWD/output/host/bin/riscv64-buildroot-linux-gnu-gcc-ar" \
  "$PWD/output/host/bin/riscv64-buildroot-linux-gnu-readelf" \
  "$LIBGCC" && echo "PASS: libgcc property"
```

### Inspect the guarded TA

Before you boot OP-TEE, have a look at the GNU property note in the guarded TA
built for xtest 1049. With LLVM you're looking for
`RISC-V feature: ZICFILP-unlabeled` or `CFI_LP_UNLABELED`:

```bash
output/host/bin/llvm-readelf -n \
  output/build/optee-test-custom/ta/zicfilp_test/a25e40ad-e1f9-4e1e-9d5b-7203c4d828c6.elf
```

With GCC, GNU readelf should report `RISC-V AND feature: CFI_LP_UNLABELED`:

```bash
output/host/bin/riscv64-buildroot-linux-gnu-readelf -n \
  output/build/optee-test-custom/ta/zicfilp_test/a25e40ad-e1f9-4e1e-9d5b-7203c4d828c6.elf
```

## Testing user-mode landing-pad enforcement with xtest 1049

[Regression test 1049](https://github.com/OP-TEE/optee_test/pull/864)
exercises U-mode landing-pad enforcement (LPE) in **11 subcases**.

To run the test simply boot the image with
`./output/images/start-qemu-lpad.sh` and at the guest Linux console enter
`xtest 1049`.

The **guarded TA** has the Zicfilp GNU property present in its ELF image. The
**unmarked TA** doesn't have that property so it takes the compatibility path
(where U-mode LPE should be disabled). On a landing-pad fault terminating the
TA the expected host result is `TEEC_ERROR_TARGET_DEAD` with origin
`TEEC_ORIGIN_TEE`. On successful calls `42` and `17` are the output values in
`params[0].value.a`; the command itself returns success. The host test doesn't
look at the fault registers, FPU state or loader logs.

| Scenarios | Purpose | Expected result |
| --- | --- | --- |
| 1049.1 Protected indirect call | Call a valid LPAD target in the guarded TA. | The call returns `42`. |
| 1049.2 Missing landing pad | Jump indirectly to a target without an LPAD in the guarded TA. | The host observes TA death with the expected error and origin. The standalone test above separately checks the trap cause and value. |
| 1049.3 Recovery after a fault | Open a fresh guarded TA session after 1049.2 to check that the core still serves requests. | The session opens and a valid indirect call returns `42`. |
| 1049.4 Fault before first FPU use | Check that the core distinguishes a landing-pad fault from a first-use FPU exception. | The guarded TA terminates. The host receives the expected TA-death error and origin. |
| 1049.5 TA without the property | Check that the compatibility path leaves LPE disabled. | The unmarked TA jumps to a non-LPAD target and returns `17`. OP-TEE logs an unguarded-TA warning. |
| 1049.6 Unmarked shared library | Attempt to load an unmarked library into the guarded TA. | The TA reports success if `dlopen()` returns a null handle. The test does not check why loading failed. |
| 1049.7 Switching TA sessions | Keep the unmarked session open across four rounds. | Each round opens a fresh guarded session, checks outputs `42` (guarded) and `17` (unmarked), then triggers a non-LPAD jump in the guarded TA and checks its death and error origin. |
| 1049.8 Guarded caller, unmarked callee | Check the guarded caller's policy after a TA-to-TA call returns. | The unmarked callee returns successfully. A subsequent non-LPAD jump terminates the guarded caller with the expected error and origin. |
| 1049.9 Unmarked caller, guarded callee | Check that the unmarked caller resumes with LPE disabled. | The guarded callee returns `42`. The caller then jumps to a non-LPAD target and returns `17`. |
| 1049.10 Guarded TA after RPC | Suspend the guarded TA with `TEE_Wait(1)` and check enforcement on resume. | The wait succeeds. A non-LPAD jump then terminates the TA with the expected error and origin. |
| 1049.11 Unmarked TA after RPC | Suspend the unmarked TA with `TEE_Wait(1)` and check that LPE stays disabled on resume. | The wait succeeds and the subsequent non-LPAD jump returns `17`. |

For more details please visit the
[milestone test notes](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/milestone6#milestone-update).
