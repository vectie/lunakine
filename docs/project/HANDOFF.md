# LunaKine Engineering Handoff

This note records repository entry points, verification commands, and operational constraints for ongoing maintenance of `vectie/lunakine`.

## Entry Points

- **Module manifest**: [moon.mod](../moon.mod) (`preferred_target = "native"`, depends on `moonbitlang/async@0.22.11`).
- **Actor core**: [actor/spec.mbt](../actor/spec.mbt), [actor/parameters.mbt](../actor/parameters.mbt), [actor/reference.mbt](../actor/reference.mbt).
- **ONNX exporter**: [onnx/export.mbt](../onnx/export.mbt) and [onnx/protobuf.mbt](../onnx/protobuf.mbt).
- **AscendCL runtime**: [ascend/runtime.mbt](../ascend/runtime.mbt) and [ascend/ascend.c](../ascend/ascend.c).
- **CLIs**: [cmd/export_onnx/main.mbt](../cmd/export_onnx/main.mbt) and [cmd/run/main.mbt](../cmd/run/main.mbt).
- **Live NPU diagnostic**: [tests/ascend_live/main.mbt](../tests/ascend_live/main.mbt) (usage details in [tests/ascend_live/README.md](../tests/ascend_live/README.md)).
- **Automation scripts**: `scripts/compile_actor.mbtx`, `scripts/test_ascend_abi.mbtx`, `scripts/test_ascend_asan.mbtx`, `scripts/verify_onnx.mbtx`.

## Build and Verification Commands

Run all commands from the repository root (`/Volumes/Vectie/Codespace/lunakine` or your checkout path):

```sh
# 1. Type-check native target with warnings treated as errors
moon check --target native --deny-warn

# 2. Run MoonBit unit tests
moon test --target native

# 3. Verify AscendCL C ABI transport, error propagation, and resource cleanup
moon run scripts/test_ascend_abi.mbtx /absolute/path/lunakine

# 4. Run ASan smoke check against the fake AscendCL test double
moon run scripts/test_ascend_asan.mbtx /absolute/path/lunakine

# 5. Update package interfaces and formatting before committing code changes
moon info && moon fmt
```

### Offline Export, Compilation, and Execution

```sh
# Export portable bundle to static batch-1 ONNX
moon run cmd/export_onnx --target native -- /absolute/bundle /absolute/actor.onnx

# Preview ATC compilation command (drop --dry-run on a CANN host)
moon run scripts/compile_actor.mbtx /absolute/bundle SOC_VERSION /absolute/compiled_actor PRECISION_MODE --dry-run

# Run a compiled .om model with an explicit libascendcl.so
moon run cmd/run --target native -- /absolute/libascendcl.so /absolute/compiled_actor.om /absolute/bundle/actor.json /absolute/input.json
```

### Live Ascend Comparison Diagnostic

```sh
moon build tests/ascend_live --release --target native --deny-warn
./_build/native/release/build/tests/ascend_live/ascend_live.exe LIBASCENDCL ACTOR.om ACTOR.json MOONROBO_COMPARISON.json NEW_REPORT.json
```

## Operational Notes and Known Constraints

- **Explicit library and SoC selection**: Always pass the full path to `libascendcl.so` at runtime and the observed `SOC_VERSION` plus `PRECISION_MODE` to `scripts/compile_actor.mbtx`. The runtime and scripts never auto-detect hardware or select precision modes automatically.
- **Session teardown order**: Close every `Session` before calling `Runtime::close()`. Keep one `Runtime` per process and serialize access to a single caller at a time.
- **Test double scope**: `tests/fake_ascendcl.c` checks FFI transport, error propagation, buffer reuse, and cleanup balance only. It does not simulate NPU math and cannot stand in for hardware validation.
- **macOS ASan behavior**: On macOS, `scripts/test_ascend_asan.mbtx` leaves mimalloc enabled and skips leak checking.
- **Hardware validation baseline**: On 2026-11-17, a full-size E1 actor compiled under CANN 9.1.0 (`must_keep_origin_dtype`, FP32 I/O) passed 1,000 live NPU calls (29,000 actions) on Ascend 310P3 (driver 26.1.1, firmware 9.0.0.9.220, kernel 6.8.0-149) with a max absolute error of `2.861e-6` against LibTorch and mean/p99 transfer-inclusive latency of `2.333/2.392 ms`.
- **Open work**: Internal FP16 execution with FP32 I/O still needs numerical qualification. Sustained thermal/timing runs and physical robot acceptance remain pending in coordination with MoonRobo.
