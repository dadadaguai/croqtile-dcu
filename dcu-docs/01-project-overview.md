# 项目分析：Croqtile 编译器

## 1. 项目定位

`croqtile-dcu/` 是 **Croqtile** 的编译器仓库（版本 `1.0.11.pre-beta`），实现了一个面向 GPU kernel 的领域特定语言（`.co` 源文件）。

核心特点：

- **AI 原生设计**：语法紧凑（一个 kernel 约 500 token），设计目标是方便 AI agent 自主编写和调优 GPU kernel。
- **编译期静态检查**：文档声称覆盖 353 项检查、7 个验证模块，包含 VALNO 符号形状推导，能在编译期发现 tile 形状不匹配、共享内存溢出、DMA/TMA 配置错误、MMA 形状/精度错误、异步屏障顺序、越界访问、动态形状约束等问题，并给出结构化诊断与修复提示。
- **多后端**：支持 CUDA/CuTe（`-t cute`）、AMD GPU/HIP（`-t hip`，实验性）、CPU（`-t cc`）、异构（`hetero`）。
- **论文**：ACM SIGOPS ATC 2026（"A Novel AI-Native GPU Kernel Programming Language for Autonomous Kernel Tuning"）。

## 2. 目录结构

| 目录/文件 | 说明 |
|-----------|------|
| `lib/` | 编译器核心：词法/语法分析（`scanner.l`、`parser.yy`，Flex + Bison）、AST（`ast.hpp`/`ast.cpp`）、编译 Pass、管线（`pipeline.hpp`/`pipeline.cpp`）、上下文与选项（`context.hpp`、`command_line.cpp`、`options.hpp`） |
| `lib/Target/GPU/` | CUDA/CuTe 后端：`cute_target.cpp`、`cute_codegen.cpp`、`dma_plan.cpp`、`fragment_layout_pass.cpp`、`wgmma_pattern.cpp` |
| `lib/Target/AMDGPU/` | AMD GPU/HIP 后端：`hip_target.cpp`、`hip_codegen.cpp`、`hip_dma_plan.cpp`、`amdgpu_adapt.hpp` |
| `lib/Target/CPU/` | CPU C++ 后端：`cc_target.cpp`、`cc_codegen.cpp` |
| `lib/Target/Hetero/` | 异构后端：`hetero_target.cpp`、`hetero_codegen.cpp` |
| `lib/Target/target_stub.cpp` | 目标注册桩 |
| `tools/choreo/choreo_main.cpp` | 主编译器 `choreo` 的入口 |
| `tools/copp/choreo_preprocess.cpp` | 预处理器 `copp` 的入口 |
| `tools/co-py/` | Python 绑定（pybind11），可在 Python 中直接构建 AST 并驱动同一编译管线 |
| `tools/co-web/` | 编译到 WASM 的浏览器版本（Playground 使用） |
| `tools/coir/` | 基于 MLIR 的 IR 工具链：`coir-gen` / `coir-opt` / `coir-codegen` |
| `tools/co-mock/` | mock 解释器/后端 |
| `tools/sdk/` | SDK 头与库 |
| `runtime/` | 注入到生成代码中的运行时头：`choreo.h`、`choreo_types.h`、`choreo_types_cute.h`、`choreo_cute.h`、`choreo_cc.h`、`choreo_vec.h`、`choreo_device_api.h` 等 |
| `scripts/*.in` | 运行时头模板（CMake 生成时嵌入编译器） |
| `tests/` | lit 风格测试：`tests/check/`、`tests/parse/`、`tests/infer/`、`tests/norm/`、`tests/gpu/`、`tests/amdgpu/`、`tests/cpu/` 等；`tests/lit.sh` 为 runner |
| `Documents/` | 语言参考与开发者文档，例如 `Documents/Developer/compilation-passes.md` |
| `Makefile` / `CMakeLists.txt` | 构建系统（CMake + Ninja 封装） |
| `extern/` | 外部依赖（如 gtest） |

## 3. 编译器总体架构

```
.co 源文件
   │  预处理 (Preprocess)
   ▼
Scanner (Flex) + Parser (Bison) → AST (AST::Program)
   │
   ▼  ASTPipeline
语义 Pass 链:  EarlySemantics → Normalizer → ShapeInference(VALNO) → TypeInference
              → LateNorm → [MapHoist] → [LoopVectorizer] → [MemoryReuse]
              → ActiveThreadsAnalysis → BufferAccessAnalyzer → SemaChecker
   │
   ▼
代码生成 Pass 链: CodegenPrepare → FenceInsertion → Target::PlanCodeGenStages()
   │
   ▼
目标后端代码生成（如 CuteCodeGen / HIPCodeGen / CCCodeGen）
   │
   ▼
产物: 目标源码(-es) / 工作脚本(-gs) / 目标文件(-c) / 可执行文件(默认) / 静态库(--lib)
```

关键抽象：

- **Target**（`lib/target.hpp`）：所有后端的基类，通过 `TargetRegistry`（`lib/target_registry.cpp`）按名字注册与创建。每个目标实现 `SupportedArchs()`、`PlanCodeGenStages()`、`MakePP()`、内存容量/对齐、特性开关等。
- **Visitor**（`lib/visitor.hpp`）：每个编译 Pass 是一个 `Visitor`，通过 `RunOnProgram(root)` 遍历 AST。
- **ASTPipeline**（`lib/pipeline.cpp`）：维护 `PipelineStage` 列表，按条件执行各 Pass 及其前后钩子。
- **CompilationContext / CCtx()**（`lib/context.hpp`）：全局编译上下文，保存目标、架构、输出类型、选项、符号表、统计信息等。
