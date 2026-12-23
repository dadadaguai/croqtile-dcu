# 编译调用链路

以 `./choreo -t cute program.co`（其它目标同理，后端实现不同）为例，梳理从进程入口到产物的完整代码调用链路。

## 1. 总览

```
main (tools/choreo/choreo_main.cpp)
 └─ CommandLine::Parse (lib/command_line.cpp)
     ├─ 解析选项 → OptionRegistry / CCtx()
     ├─ 选择输出类型 OutputKind（-es/-gs/-c/--lib/默认）
     └─ TargetRegistry::Create(target) → Target 实例（如 CuteTarget / AMDGPUTarget）
 └─ SingleFileCompile
     └─ CompileInput
         ├─ Target::MakePP() → Preprocess::Process()        (预处理)
         ├─ Scanner (scanner.l) + Parser (parser.yy)         (词法/语法 → AST)
         └─ ASTPipeline::PlanAllRoutines()
             ├─ PlanSemanticRoutine()                        (语义 Pass 链)
             ├─ PlanCodeGenRoutine()                         (代码生成 Pass 链)
             └─ RunOnProgram(AST)                            (逐 Pass 执行)
                 └─ 目标后端 CodeGen（如 CuteCodeGen）
                     ├─ -es → EmitSource()                   (输出目标源码)
                     ├─ -gs → EmitScript()                   (输出构建脚本)
                     └─ -c/默认/--lib → CompileWithScript()  (写临时脚本并执行外部编译器)
```

## 2. 入口与选项解析

1. **`main()`** —— `tools/choreo/choreo_main.cpp:343`
   - 构造 `CommandLine cl; cl.Parse(argc, argv)`（`lib/command_line.cpp`）。
   - 多文件 `--lib` 模式进入 `MultiFileLibDriver()`（`choreo_main.cpp:48`）：为每个输入并行 fork `choreo --suppress-main -c` 子进程（`.cpp` 文件用目标宿主编译器），最后 `ar rcs` 归档。
   - 否则进入 `SingleFileCompile()`（`choreo_main.cpp:311`）→ `CompileInput()`（`choreo_main.cpp:234`）。

2. **`CommandLine::Parse`**（`lib/command_line.cpp`）
   - 解析 `-t/--target`、`-arch`、`-es`、`-gs`、`-c`、`--lib`、`-o` 等，写入 `OptionRegistry` 与 `CCtx()`（`CompilationContext`，`lib/context.hpp`）。
   - 决定 `OutputKind`（`command_line.cpp:525-552`）：
     - `-E` → `PreProcessedCode`
     - `--lib` → `TargetLibrary`
     - `-es` → `TargetSourceCode`
     - `-c` → `TargetModule`
     - `-gs` → `ShellScript`
     - 仅 `--target-info` 报告 → `TargetSourceCode`（输出 `/dev/null`）
     - 默认 → `TargetExecutable`
   - 通过 `TargetRegistry::Create(ToLower(target))` 创建目标实例（`command_line.cpp:453`，`lib/target_registry.cpp:34`）；目标通过静态注册表登记，例如：
     - `cute`：`lib/Target/GPU/cute_target.cpp`（`CuteTarget`）
     - `hip`：`lib/Target/AMDGPU/hip_target.cpp:312`（`AMDGPUTarget`，Name=`hip`）
     - `cc`：`lib/Target/CPU/cc_target.cpp`
     - `hetero`：`lib/Target/Hetero/hetero_target.cpp`
   - 若指定 `-arch`，调用 `CCtx().AddArch(...)`（`lib/context.hpp:775`）；`-arch=native` 触发 `Target::ResolveNativeArch()` 探测本地硬件，不支持的架构会触发 `choreo_unreachable`（`lib/context.hpp:786-791`）。

## 3. 前端：预处理与解析

`CompileInput()`（`tools/choreo/choreo_main.cpp:234`）：

1. **预处理**：`CCtx().GetTarget().MakePP(stream)` 返回 `Preprocess` 对象（`lib/target.hpp:730`，`lib/preprocess.hpp:29`），调用 `Process(input)`（`lib/preprocess.cpp`）处理宏、条件编译、host/device 代码分离等。`-E` 模式到此即输出。
2. **词法分析**：`Scanner`（`lib/scanner.l`，Flex，934 行）。
3. **语法分析**：`Parser`（`lib/parser.yy`，Bison，3562 行）解析为全局 AST 根 `AST::Program root`（`lib/ast.cpp`）。支持 `ChoreoFeature::HDRPARSE` 时先解析 device kernel 部分。
4. `-e` 时直接 `CompilerAPI::GetAST().Print()` 后退出。

## 4. 语义 Pass 链

`ASTPipeline::PlanAllRoutines()` = `PlanSemanticRoutine().PlanCodeGenRoutine()`（`lib/pipeline.hpp:108`）。

`PlanSemanticRoutine()`（`lib/pipeline.cpp:268-330`）按顺序注册：

| 顺序 | Pass（Visitor 类） | 主要文件 | 作用 |
|------|--------------------|----------|------|
| 0 | （动作）`SavePreSemaRoot` | `pipeline.cpp:271` | 异构编译时保存干净的 AST 副本 |
| 1 | `EarlySemantics` | `lib/earlysema.cpp` | 早期语义检查（上下文合法性、基本规则） |
| 2 | `Normalizer` | `lib/normalize.hpp` | AST 规范化/去糖（parallel-by 归一、隐式变量填充等） |
| 3 | `ShapeInference` | `lib/shapeinfer.cpp` | 形状推断，内置 VALNO 值编号与符号推导（`lib/valno.hpp`、`lib/symbexpr.hpp`） |
| 4 | `TypeInference` | `lib/typeinfer.cpp` | 类型、存储限定、chunk 形状等推断 |
| 5 | （动作）设置全局符号表 | `pipeline.cpp:283-286` | `-i`/`-ii` 或 `-vn` 在此可中止并输出 |
| 6 | `LateNorm` | `lib/latenorm.hpp` | 推断后的后置规范化 |
| 7 | （动作）设置全局符号表 / dump symtab | `pipeline.cpp:289-294` | `DUMP_SYMTAB` 等 |
| 8 | `Visualizer`（条件） | `lib/visualize.hpp` | `VISUALIZE` 环境变量/选项时输出 DMA 可视化并中止 |
| 9 | `MapHoist`（条件） | `lib/map_hoist.hpp` | 将循环不变的 `buffer.map` 提升出 `foreach` |
| 10 | `LoopVectorizer`（条件） | `lib/loop_vectorize.cpp` | 目标支持向量化且未禁用时进行循环向量化 |
| 11 | `MemoryReuse`（条件） | `lib/mem_reuse.cpp` | 目标支持内存分配且启用时复用缓冲区 |
| 12 | `ActiveThreadsAnalysis` | `lib/active_threads.hpp` | 计算 `inthreads` 作用域活跃线程数 |
| 13 | `BufferAccessAnalyzer` | `lib/buffer_access_analysis.cpp` | 记录有序 buffer 读写日志，供 FenceInsertion 使用 |
| 14 | `SemaChecker` | `lib/semacheck.cpp` | 全量语义检查（形状一致性、存储限定、越界、屏障顺序等） |

## 5. 代码生成 Pass 链

`PlanCodeGenRoutine()`（`lib/pipeline.cpp:332-349`）：

1. 若 `NoCodegen()`（例如 `-sa=CHECK` 或仅做检查）则设置 `abend`。
2. `CodegenPrepare`（`lib/codegen_prepare.hpp`）。
3. `FenceInsertion`（`lib/fence_insertion.cpp`）：依据第 4 节记录的 buffer 访问日志插入/标注 DMA 生产者/消费者 fence。
4. 委托目标：`CCtx().GetTarget().PlanCodeGenStages(*this)`（`pipeline.cpp:343`）。

各后端的 `PlanCodeGenStages()` 会继续往管线追加后端专属 Pass，例如：

- **GPU/CuTe**（`lib/Target/GPU/cute_target.cpp:174-182`）：
  `GPUAdaptor` → `FragmentLayoutPass` → `DMAPlan` → `MemUsageCheck` → `AssertSite` →（条件）`DmaResourceAllocation` → `Cute::CuteCodeGen`
- **AMDGPU/HIP**（`lib/Target/AMDGPU/hip_target.cpp:289-298`）：
  输出 experimental 警告，然后 `AMDGPUAdaptor` → `HIP::HIPDMAPlan` → `MemUsageCheck` → `AssertSite` → `HIP::HIPCodeGen`
- **CPU/cc**：对应 `lib/Target/CPU/cc_target.cpp` 的 `CCCodeGen`。
- **Hetero**：`lib/Target/Hetero/hetero_target.cpp` 的 `HeteroCodeGen`。

## 6. 管线执行

`ASTPipeline::RunOnProgram(AST::Node& root)`（`lib/pipeline.cpp:123-266`）：

- 遍历 `pl`（`std::vector<PipelineStage>`）；
- 每个阶段先判断 `pred`（条件），再执行 `Visitor::RunOnProgram(root)`（`lib/visitor.hpp:264`）；
- 每个 Visitor 返回 false 则记录 `state = ps.v->Status()` 并终止；`abend` 置位则跳过后续；
- 执行 `cond_action` / `action` 钩子（更新符号表、设置 abend 等）；
- 可选按 Pass 计时（`--stats`/timing 相关）与 visitor 校验（`vf.RunOnProgram(root)`）。

## 7. 产物输出（以 CuTe 后端为例）

`CuteCodeGen::AfterVisitImpl()`（`lib/Target/GPU/cute_codegen.cpp:1316`）在遍历到 `AST::Program` 结束时按 `CCtx().GetOutputKind()` 分支（`cute_codegen.cpp:1331-1362`）：

- `TargetSourceCode` / `DeviceSourceOnly` → `EmitSource()`（`cute_codegen.cpp:10850`）：输出生成的目标源码（内嵌 `runtime/` 头，模板来自 `scripts/*.in`）。
- `ShellScript`（`-gs`）→ `EmitScript()`（`cute_codegen.cpp:10939`）：输出 bash 工作脚本，包含：
  - 写入运行时头文件与生成的 `.cu` 源码；
  - 调用 `nvcc` 编译（`-fc` 时走 `EmitFastCompileCache()`（`cute_codegen.cpp:10879`）缓存预编译 CuTe 运行时对象）；
  - 支持 `--execute`、`--compile-link`、`--compile-module`、`--lib` 等动作。
- `TargetModule` / `TargetExecutable` / `TargetLibrary` → `CompileWithScript(action)`（`cute_codegen.cpp:11152`）：生成临时脚本（`/tmp/choreo_cute_script_XXXXXX`），`system("bash <script> --compile-module|--compile-link|--lib")` 间接调用 `nvcc` 产出 `.o` / 可执行文件 / `.a`。

HIP 后端的对应实现见 `lib/Target/AMDGPU/hip_codegen.cpp:159-176`（输出分支）、`:2670`（`EmitScript`）、`:2774`（`CompileWithScript`）。

## 8. 辅助入口的链路差异

- **`copp`**（`tools/copp/choreo_preprocess.cpp`）：`main` → `CommandLine::Parse` → `Target::MakePP(output)->Process(input)`，只做预处理。
- **`co-py`**（`tools/co-py/`）：通过 pybind11 在 Python 中构造 AST，直接调用同一 `ASTPipeline`，不读 `.co` 文件。
- **`coir`**（`tools/coir/`）：独立 MLIR 路线 `.co → coir-gen → CoIR MLIR → coir-opt → coir-codegen → C++`。
- **`co-web`**（`tools/co-web/`）：把同一编译器编译为 WASM，在浏览器内运行。

## 9. 一句话总结

```
main → CommandLine::Parse → TargetRegistry 创建后端
     → Preprocess → Scanner/Parser → AST
     → ASTPipeline 语义 Pass（SEMA→NORM→VALNO/INFER→LATENORM→CHECK…）
     → ASTPipeline 生成 Pass（CodegenPrepare→FenceInsertion→后端 Pass）
     → 后端 CodeGen → EmitSource / EmitScript / CompileWithScript(外部编译器) → 产物
```
