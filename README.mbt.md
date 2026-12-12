# LunaKine

[中文文档](README_CN.md) | [Product Contract](docs/PRODUCT_CONTRACT.md)

LunaKine is a native actor inference runtime initially targeting compiled models
on Huawei Ascend. It lives in its own repository, separate from LunaFlux (LLM
inference) and MoonRobo (LibTorch/CUDA training and robot control).

The public Ascend API exposes `Runtime` and `Session` ownership alongside
numeric run-into calls. Native handle types stay private, so callers never
receive raw vendor handles.

The runtime executes numeric actor programs only. Robot calibration, motion
references, observations, and SDK commands remain with the caller. Portable
artifacts and offline conversion stay decoupled from native device execution.

Packages are split by responsibility:

| Package | Purpose |
| --- | --- |
| `actor` | Portable ELU encoder/decoder specification, FP32 parameter encoding, and explicit offline reference evaluation. |
| `onnx` | Static batch-one ONNX export with normalization, ELU/tanh, branch ordering, and action masking. No training framework or Python dependency. |
| `ascend` | Explicit AscendCL runtime/session ownership and preallocated FP32 input/output buffers for compiled models. |
| `cmd/export_onnx` | Convert a portable bundle to ONNX. |
| `cmd/run` | Execute a compiled actor through a selected AscendCL library. |

Each portable bundle holds `actor.json` and `parameters.f32`. MoonRobo's export
also writes `actor.onnx` and its own `robot.json` companion. Parameters use
little-endian FP32 storage: each encoder layer writes row-major `[out,in]`
weights followed by its bias, and each decoder layer follows the same layout.
Numeric history runs oldest-to-newest, with reference preview passed as a second
input. Robot joint interpretation belongs in MoonRobo, not here.

From the LunaKine root:

```sh
moon check --target native --deny-warn
moon run scripts/test_ascend_abi.mbtx /absolute/path/lunakine
moon run cmd/export_onnx --target native -- /absolute/bundle /absolute/actor.onnx
moon run scripts/compile_actor.mbtx /absolute/bundle SOC_VERSION /absolute/compiled_actor PRECISION_MODE --dry-run
moon run cmd/run --target native -- /absolute/libascendcl.so /absolute/compiled_actor.om /absolute/bundle/actor.json /absolute/input.json
```

The run command reads flattened `history` and `goals` arrays from `input.json`.
Create one runtime per process and share it across sessions on a single selected
device, with one caller at a time. Always close sessions before closing the
runtime. Successful native runs reuse preallocated device buffers and datasets,
and model I/O must be static FP32 with inputs named `history` and `goals` plus
one action output.

ATC compilation requires an installed, compatible CANN toolchain and the exact
reported SoC. Precision is always explicit. The compiler script never picks a
card or precision mode automatically, and internal FP16 execution with FP32 I/O
still needs numerical qualification. Missing libraries or unsupported model I/O
return errors instead of falling back to reference execution.

The software ABI tests load a small, explicitly selected test library to verify
transport, error propagation, buffer reuse, and resource balance. They do not
simulate NPU arithmetic. `scripts/test_ascend_asan.mbtx` adds an ASan smoke check
without altering the shared MoonBit toolchain. On macOS, mimalloc stays enabled
and that smoke run does not perform leak checking.

An existing full-size E1 actor has been exported and checked against LibTorch
and independent ONNX Runtime across three fixed input sets. On 2026-11-17, its
actual Ascend 310P3 deployment passed CANN 9.1.0 ATC compilation with FP32 I/O
and `must_keep_origin_dtype`, followed by 1,000 native NPU calls verifying
29,000 actions. After the authorized reboot on kernel 6.8.0-149, the same
comparison passed again with a maximum absolute LibTorch error of 2.861e-6 and
transfer-inclusive mean/p99 latency of 2.333/2.392 ms. Driver 26.1.1 loads
automatically and firmware 9.0.0.9.220 is confirmed active. The separate
`tests/ascend_live` diagnostic records this sampled comparison, while sustained
timing and physical robot acceptance remain pending. See MoonRobo's
[phase plan](../moonrobo/docs/LUNAKINE_IMPLEMENTATION_PLAN.md) for exact evidence
and remaining implementation work.
