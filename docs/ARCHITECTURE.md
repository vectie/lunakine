# LunaKine Architecture

LunaKine (`vectie/lunakine`) is a MoonBit-native actor inference runtime targeting compiled models on Huawei Ascend. Its design keeps portable actor math, offline ONNX export, and native AscendCL execution in separate packages with explicit ownership and no hidden runtime fallbacks.

## Package Structure

| Package / Directory | Key Files | Responsibility |
| --- | --- | --- |
| `actor` | `spec.mbt`, `parameters.mbt`, `reference.mbt` | Portable actor `Spec` and `Normalization` types, validation, little-endian FP32 parameter codec, and explicit offline `Reference` evaluator. |
| `onnx` | `export.mbt`, `protobuf.mbt` | Pure MoonBit static batch-one ONNX protobuf encoder (IR 8, opset 13) with FP32 weights, normalization, `Gemm`/`Elu`/`Tanh`, branch ordering, and action masking. |
| `ascend` | `runtime.mbt`, `ascend.c` | Public `Runtime` and `Session` API over a private C boundary that dynamically loads an explicit `libascendcl.so` and reuses preallocated device buffers. |
| `cmd/export_onnx` | `main.mbt` | CLI converting a portable bundle (`actor.json` and `parameters.f32`) into a static batch-one `actor.onnx`. |
| `cmd/run` | `main.mbt` | CLI running a compiled `.om` model through a caller-specified AscendCL library using JSON `history` and `goals` inputs. |
| `tests/ascend_live` | `main.mbt`, `README.md` | Standalone diagnostic executable comparing 1,000 live NPU calls against saved MoonRobo LibTorch and portable-reference fixtures. |
| `tests` | `fake_ascendcl.c` | Minimal C test double verifying ABI transport, error propagation, buffer reuse, and cleanup without simulating NPU math. |
| `scripts` | `compile_actor.mbtx`, `test_ascend_abi.mbtx`, `test_ascend_asan.mbtx`, `verify_onnx.mbtx` | MoonBit automation scripts for ATC compilation, ABI and ASan verification, and Polygraphy ONNX cross-checking. |

## End-to-End Data and Control Flow

1. **Portable bundle input**: Callers supply `actor.json` (`Spec`) and `parameters.f32` (row-major `[out, in]` FP32 weights followed by bias for each encoder and decoder layer).
2. **Validation and offline reference (`actor`)**: `Spec::validate` checks dimensions, normalization arrays, action mask, and finite values. `decode_parameters` verifies byte length and finiteness. `Reference::prepare` and `Reference::run` evaluate the actor on CPU only when invoked directly for testing or offline comparison.
3. **Static ONNX export (`onnx`, `cmd/export_onnx`)**: `onnx.encode` validates the bundle and emits an IR 8 / opset 13 protobuf byte stream with static batch-one FP32 inputs named `history` and `goals` and one FP32 output named `actions`. No Python or training framework is involved.
4. **Offline ATC compilation (`scripts/compile_actor.mbtx`)**: An operator invokes Huawei CANN `atc` with an explicit `SOC_VERSION` and `PRECISION_MODE` to produce a compiled `.om` artifact.
5. **Native AscendCL execution (`ascend`, `cmd/run`)**:
   - `Runtime::open(library_path)` dynamically loads the caller-specified `libascendcl.so` and initializes AscendCL.
   - `Runtime::prepare(model_path, spec, device?)` validates `spec`, checks the device index, loads the `.om` model, verifies static FP32 I/O names and shapes (`history`, `goals`, `actions`), and preallocates device buffers and ACL datasets.
   - `Session::run_into(history, goals, actions)` copies host `FixedArray[Float]` inputs into the preallocated device buffers, executes the model synchronously, and copies FP32 outputs back into `actions`.
   - `Session::close()` releases model and buffer resources before `Runtime::close()` finalizes AscendCL and unloads the library.

## Public Interfaces

- **`vectie/lunakine/actor`**: `Spec`, `Normalization`, `Reference`, `ActorError`, `encode_parameters`, `decode_parameters`, `finite`.
- **`vectie/lunakine/onnx`**: `encode(@actor.Spec, BytesView) -> Bytes raise @actor.ActorError`.
- **`vectie/lunakine/ascend`**: `Runtime` (`open`, `prepare`, `close`), `Session` (`run_into`, `close`), `AscendError`.

## Boundaries and Isolation Rules

- **Private native handles**: `RuntimeHandle` and `SessionHandle` stay private inside `ascend/runtime.mbt` and map to C functions (`lk_runtime_*`, `lk_session_*`) in `ascend/ascend.c`. Callers never touch raw AscendCL pointers.
- **No silent fallback**: Missing libraries, incompatible `.om` I/O descriptors, or device errors raise `AscendError::ExecutionError`. Execution never falls back to `actor.Reference`.
- **Single-process, single-caller ownership**: Open one `Runtime` per process on the chosen device, run one caller at a time, and close all `Session` instances before closing `Runtime`. If `Runtime::close` reports a busy or error state, native ownership stays intact so the caller can retry after closing sessions.
- **Cross-repository separation**: LunaKine executes numeric actor programs only. MoonRobo owns training, LibTorch/CUDA workflows, robot calibration, `robot.json`, observations, and SDK control. LunaFlux owns LLM inference. Neither repository is imported here.

For capability status and scope limits, see [Product Contract](PRODUCT_CONTRACT.md).
