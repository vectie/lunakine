# LunaKine Product Contract

## Component Class and Maturity

- **Module**: `vectie/lunakine` (`0.1.0`, Apache-2.0, `preferred_target = "native"`)
- **Component Class**: Native actor inference runtime and offline portable model export toolkit
- **Maturity**: Prototype validated on target hardware (Ascend 310P3 with CANN 9.1.0). Sampled numerical equivalence against LibTorch and ONNX Runtime and 1,000-call NPU execution are verified. Sustained runtime timing and physical robot acceptance remain open.

## Owned Responsibilities

LunaKine owns numeric actor representation, standalone ONNX export, and explicit native AscendCL execution:

- **Portable actor specification and reference math (`actor`)**: Define and validate `Spec` and `Normalization`, encode and decode little-endian FP32 parameter blobs (`parameters.f32`), and run explicit offline reference evaluation via `Reference::prepare` and `Reference::run`.
- **Standalone ONNX export (`onnx`, `cmd/export_onnx`)**: Encode a validated `Spec` and FP32 parameter buffer into static batch-one ONNX protobuf bytes with normalization, ELU/tanh activations, branch ordering, and action masking, without Python or training framework dependencies.
- **Explicit AscendCL runtime and session execution (`ascend`, `cmd/run`)**: Manage `Runtime` and `Session` lifecycle over a caller-selected `libascendcl.so`, keep raw native handles private, validate static FP32 model I/O (`history`, `goals`, and one action output), and reuse preallocated device buffers across `Session::run_into` calls.
- **Compilation and verification tooling (`scripts/`, `tests/ascend_live`)**: Provide explicit ATC compilation wrappers (`scripts/compile_actor.mbtx`), software ABI and ASan verification scripts (`scripts/test_ascend_abi.mbtx`, `scripts/test_ascend_asan.mbtx`, `scripts/verify_onnx.mbtx`), and the live Ascend comparison diagnostic (`tests/ascend_live`).

## Excluded Responsibilities

LunaKine intentionally excludes adjacent robotics, training, and LLM concerns:

- **LLM inference**: Owned by LunaFlux.
- **Training, CUDA/LibTorch execution, and robot control**: Owned by MoonRobo, including robot calibration, joint interpretation, `robot.json` metadata, motion references, observations, and robot SDK commands.
- **Implicit hardware or precision selection**: LunaKine does not auto-detect SoC versions, choose accelerator cards, or pick ATC precision modes automatically.
- **Silent fallback execution**: Missing AscendCL libraries, incompatible model I/O, or native runtime failures return explicit errors and never fall back to offline CPU reference evaluation.

## Current Capability Matrix

| Area | Package / Tool | Current Status | Notes |
| --- | --- | --- | --- |
| Actor spec, FP32 codec, reference evaluator | `actor` | Implemented | Validates `Spec`, encodes/decodes row-major `[out,in]` FP32 weights and biases, checks finite values. |
| Static batch-1 ONNX export | `onnx`, `cmd/export_onnx` | Implemented | Pure MoonBit protobuf emission. No Python or training framework required. |
| Native AscendCL runtime & session | `ascend`, `cmd/run` | Implemented | Explicit `Runtime::open`/`close`, `Runtime::prepare`, `Session::run_into`/`close`. Reuses preallocated buffers. |
| Software ABI & ASan verification | `scripts/test_ascend_abi.mbtx`, `scripts/test_ascend_asan.mbtx` | Implemented | Uses `tests/fake_ascendcl.c` to verify transport, error propagation, buffer reuse, and resource cleanup. |
| ATC compilation wrapper | `scripts/compile_actor.mbtx` | Implemented | Supports `--dry-run` and requires explicit `SOC_VERSION` and `PRECISION_MODE`. |
| Live Ascend 310P3 comparison | `tests/ascend_live` | Validated (sampled) | Verified 1,000 NPU calls (29,000 actions) against LibTorch with max abs error `2.861e-6` and mean/p99 latency `2.333/2.392 ms` on CANN 9.1.0 (`must_keep_origin_dtype`). |
| Internal FP16 execution with FP32 I/O | `scripts/compile_actor.mbtx` | Unqualified | Requires explicit numerical qualification before adoption. |
| Sustained load & physical robot acceptance | External / MoonRobo | Pending | Out of scope for sampled `tests/ascend_live` probe. |

## Quick Start and Verification Commands

Run all commands from the repository root:

```sh
# Type-check native target with warnings denied
moon check --target native --deny-warn

# Run MoonBit unit tests
moon test --target native

# Run software ABI test against fake AscendCL library
moon run scripts/test_ascend_abi.mbtx /absolute/path/lunakine

# Run ASan smoke check
moon run scripts/test_ascend_asan.mbtx /absolute/path/lunakine

# Export a portable bundle to static batch-1 ONNX
moon run cmd/export_onnx --target native -- /absolute/bundle /absolute/actor.onnx

# Preview ATC compilation command (requires CANN toolchain for actual execution)
moon run scripts/compile_actor.mbtx /absolute/bundle SOC_VERSION /absolute/compiled_actor PRECISION_MODE --dry-run

# Execute a compiled .om model with an explicit libascendcl.so
moon run cmd/run --target native -- /absolute/libascendcl.so /absolute/compiled_actor.om /absolute/bundle/actor.json /absolute/input.json
```

For live Ascend hardware comparison against saved MoonRobo fixtures:

```sh
moon build tests/ascend_live --release --target native --deny-warn
./_build/native/release/build/tests/ascend_live/ascend_live.exe LIBASCENDCL ACTOR.om ACTOR.json MOONROBO_COMPARISON.json NEW_REPORT.json
```

## Boundaries and Limitations

- **Single-process, single-caller concurrency model**: Create one `Runtime` per process, share it across sessions on a single selected device, and invoke it from one caller at a time. Close every `Session` before closing the `Runtime`.
- **Strict static FP32 model contract**: Compiled models must expose static FP32 inputs named `history` and `goals` and a single static FP32 action output matching `actor.json`.
- **Host toolchain requirements**: Actual `.om` compilation requires an installed CANN toolchain matching the exact target SoC. Software ABI tests (`tests/fake_ascendcl.c`) do not simulate NPU arithmetic and cannot substitute for hardware acceptance.
- **macOS ASan scope**: On macOS, `scripts/test_ascend_asan.mbtx` keeps mimalloc enabled and skips leak checking.
- **Acceptance scope**: Hardware evidence to date covers sampled comparison and 1,000-call reuse on Ascend 310P3 (driver 26.1.1, firmware 9.0.0.9.220, kernel 6.8.0-149). Long-duration thermal/timing stability and physical robot qualification remain pending.
