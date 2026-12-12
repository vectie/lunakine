# LunaKine

[English](README.md) | [Product Contract](docs/PRODUCT_CONTRACT.md)

LunaKine 是一个原生 actor 推理运行时，首个目标平台为华为 Ascend 上的编译后模型。它位于独立仓库中，与负责 LLM 推理的 LunaFlux 及负责 LibTorch/CUDA 训练和机器人控制的 MoonRobo 相互分离。

公开的 Ascend API 暴露 `Runtime` 与 `Session` 的显式所有权，以及面向预分配缓冲区的数值推理调用。底层原生句柄类型全部保持私有，调用方不会接触原始厂商句柄。

该运行时只执行数值化的 actor 程序。机器人标定、运动参考、观测采集及 SDK 指令由调用方负责。可移植产物和离线转换也与原生设备执行保持解耦。

各包按职责拆分如下：

| 包 | 职责 |
| --- | --- |
| `actor` | 可移植 ELU 编解码器规格、FP32 参数编码，以及显式离线参考求值。 |
| `onnx` | 静态 batch-1 ONNX 导出，涵盖归一化、ELU/tanh 激活、分支顺序与动作掩码，无训练框架或 Python 依赖。 |
| `ascend` | 显式 AscendCL 运行时与会话所有权管理，为编译后模型复用预分配的 FP32 输入输出缓冲区。 |
| `cmd/export_onnx` | 将可移植 bundle 转换为 ONNX 文件。 |
| `cmd/run` | 通过指定 AscendCL 动态库执行编译后的 actor 模型。 |

每个可移植 bundle 包含 `actor.json` 与 `parameters.f32`。MoonRobo 的导出流程还会额外写入 `actor.onnx` 及其自用的 `robot.json` 伴随文件。参数采用小端序 FP32 存储：每层编码器按行优先 `[out,in]` 顺序依次写入权重与偏置，解码器各层沿用同一布局。数值历史帧按从旧到新排列，参考预览作为第二路输入传入。机器人关节语义解释归属 MoonRobo，不在此处处理。

在 LunaKine 仓库根目录执行以下命令：

```sh
moon check --target native --deny-warn
moon run scripts/test_ascend_abi.mbtx /absolute/path/lunakine
moon run cmd/export_onnx --target native -- /absolute/bundle /absolute/actor.onnx
moon run scripts/compile_actor.mbtx /absolute/bundle SOC_VERSION /absolute/compiled_actor PRECISION_MODE --dry-run
moon run cmd/run --target native -- /absolute/libascendcl.so /absolute/compiled_actor.om /absolute/bundle/actor.json /absolute/input.json
```

运行命令会从 `input.json` 读取展平后的 `history` 与 `goals` 数组。每个进程只需创建一个运行时实例，并在同一选定设备上由多个会话共享，每次仅限单个调用方访问。关闭运行时前必须先关闭所有会话。原生执行成功时会复用预分配的设备缓冲区与数据集，模型 I/O 必须为静态 FP32，包含名为 `history` 与 `goals` 的两路输入以及单路动作输出。

ATC 编译要求本机已安装兼容的 CANN 工具链，并明确指定实际探测到的 SoC 型号。精度模式始终由人工显式传入。编译脚本不会自动选择加速卡或精度模式，采用 FP32 I/O 搭配内部 FP16 执行的方案仍需数值精度验证。缺失动态库或模型 I/O 不兼容时会直接报错，不会静默回退到离线参考求值。

软件 ABI 测试会显式加载一个轻量测试库，用来校验数据传输、错误传递、缓冲区复用及资源回收平衡，但不会模拟 NPU 算术运算。`scripts/test_ascend_asan.mbtx` 增加了 ASan 冒烟检查，且不会改动共享的 MoonBit 工具链。在 macOS 上，mimalloc 仍保持启用，该冒烟测试不执行内存泄漏检测。

一套完整的现有 E1 actor 已导出，并在三组固定输入上与 LibTorch 及独立 ONNX Runtime 核对通过。2026-11-17，该模型在实际 Ascend 310P3 硬件上通过了 CANN 9.1.0 的 ATC 编译（FP32 I/O，开启 `must_keep_origin_dtype`），随后完成 1,000 次原生 NPU 调用并校验 29,000 个动作输出。在内核 6.8.0-149 授权重启后，同一对比测试再次通过：相对 LibTorch 的最大绝对误差为 2.861e-6，含主机与设备传输在内的均值及 p99 延迟分别为 2.333 ms 与 2.392 ms。驱动 26.1.1 可自动加载，固件 9.0.0.9.220 已确认生效。独立的 `tests/ascend_live` 诊断程序记录了这次抽样对比，持续稳定性计时与实体机器人验收仍待完成。完整证据与后续工作见 MoonRobo 的 [阶段计划](../moonrobo/docs/LUNAKINE_IMPLEMENTATION_PLAN.md)。
