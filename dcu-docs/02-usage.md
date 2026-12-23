# 使用方法

## 1. 环境要求

- C++17 编译器（GCC 9.0+ 或 Clang 5.0+）
- CMake 3.18+、Ninja
- Flex、Bison（解析器生成）
- CUDA Toolkit 12.0+（使用 `cute` 目标时）
- NVIDIA GPU SM 9.0+（Hopper，完整体验）；AMD GPU 需要 ROCm（使用 `hip` 目标时）

首次 `make` 时 CMake 会自动下载部分工具链依赖（flex/bison、CUTLASS、GoogleTest 等）。

## 2. 构建

```bash
make              # Release 构建（CMake + Ninja），输出 build-release/
make debug        # Debug 构建，输出 build-debug/
make release      # 显式 Release 构建
make JOBS=4 test  # 并行跑测试
make clean        # 清理构建产物
```

构建产物会在仓库根目录创建两个软链接：

- `./choreo` —— 主编译器
- `./copp` —— 预处理器

构建相关说明：

- 不要直接调用 `cmake`，应通过 `Makefile` 构建（Makefile 会配置目标相关参数与特性开关）。
- `CROQ_TARGET` 控制编译哪些后端，默认 `all`。可选后端目录名或别名（见各后端 `target.aliases`）：`gpu`/`cute`/`nvptx`、`amdgpu`/`hip`、`cpu`/`cc`、`hetero`。例如只编 HIP 后端：
  ```bash
  make CROQ_TARGET=amdgpu
  ```
- `CHOREO_DEFAULT_TARGET` 控制未显式传 `-t` 时的默认目标，默认 `cute`。
- 其他构建目标：`make sdk`、`make sdk-install`、`make sdk-test`、`make package`、`make package-full`。

## 3. 编译器命令行用法

`choreo` 读取 `.co` 源文件，经过多 Pass 管线输出目标代码或可执行程序。

### 3.1 基本流程

```bash
# 1) 只生成目标源码（不调用目标编译器），用于检查/阅读
./choreo -t cute -es program.co

# 2) 生成"工作脚本"，脚本内包含调用 nvcc/hipcc 编译和运行的逻辑
./choreo -t cute -gs program.co -o run.sh
bash run.sh --execute

# 3) 直接编译为可执行文件（默认 a.out）
./choreo -t cute program.co

# 4) 只编译为对象文件，不链接（默认 a.o）
./choreo -t cute -c program.co

# 5) 编译为静态库（.a），支持多输入文件
./choreo -t cute --lib program.co -o libprogram.a
```

### 3.2 目标（`-t/--target`）

| 目标 | 说明 |
|------|------|
| `cute` | NVIDIA GPU，CUDA + CuTe（SM 70+，完整特性需 SM 90+） |
| `hip` | AMD GPU，HIP（实验性，需 ROCm；详见 [04-hip-usage.md](04-hip-usage.md)） |
| `cc` | 可移植 CPU C++ 代码 |
| `hetero` | 异构 offload 目标 |

可用 `./choreo --help-target` 查看当前编译版本支持的目标列表。

### 3.3 常用选项

| 选项 | 说明 |
|------|------|
| `-es` | 只输出目标源码（`OutputKind::TargetSourceCode`），不调用目标编译器 |
| `-gs` / `--generate-script` | 生成目标构建脚本（`OutputKind::ShellScript`） |
| `-c` / `--compile` | 编译为目标对象，不链接（`OutputKind::TargetModule`，默认输出 `a.o`） |
| `--lib` | 编译并归档为静态库 `.a`（`OutputKind::TargetLibrary`，自动 `-fPIC` 并抑制用户 `main`）；多文件仅支持此模式 |
| `-o <file>` | 指定输出文件名（默认：可执行 `a.out`，对象 `a.o`，库 `a.a`） |
| `-t <target>` / `--target` | 选择目标后端 |
| `-arch=<arch>` | 指定目标架构（如 `sm_90a`、`gfx1030`、`native`）。`native` 会探测本地硬件 |
| `-E` | 只做预处理（等价于 `copp`） |
| `-fc` | 快速编译：使用缓存的预编译 CuTe 运行时 |
| `-rtc=<level>` | 运行时检查等级：`none`/`entry`/`low`/`medium`/`high`/`all` |
| `-zero-cost` | 零开销模式：禁用所有运行时检查 |
| `-v` / `--verbose` | 显示编译器调用的外部程序 |
| `--stats` | 打印断言/评估统计信息 |
| `--version` / `-V` | 打印版本与源码修订号 |
| `--print-features` | 打印当前目标/架构支持的语言与目标特性后退出 |
| `--target-info` | 输出目标信息（JSON 报告） |
| `--api=<cffi\|sglang>` | 生成代码的 API 模式，默认 `cffi` |
| `--device-namespace=<ns>` | 将生成的 device kernel 包进命名空间 |

### 3.4 调试/诊断选项

| 选项 | 说明 |
|------|------|
| `-e` | 解析后直接 dump AST |
| `-i` / `-ii` | 显示类型推断结果（`-ii` 含 stride 等细节） |
| `-pa=<PASS>` | 打印指定 Pass 执行后的 AST（如 `-pa=NORM`、`-pa=INFER`、`-pa=CHECK`） |
| `-sa=<PASS>` / `--stop-after=<PASS>` | 在指定 Pass 后停止编译 |
| `-vn` | 值编号（VALNO）追踪输出 |
| `-ddir=<dir>` | 编译器调试产物目录（默认 `./build/`） |
| `--dump-fence-insertion` | 打印 FenceInsertion 计算出的 DMA fence 标注 |

环境变量：`DUMP_SYMTAB`（dump 符号表）、`VISUALIZE`（输出 DMA 可视化）、`CHOREO_VERBOSE`（打印子命令）。

## 4. 测试

测试使用 lit 风格，测试文件内通过 `// RUN: ... | FileCheck ...` 注释驱动，并可用 `// REQUIRES: TARGET-AMDGPU` 等标记按目标/架构过滤。

```bash
make test                                   # 构建 + 全量测试
./tests/lit.sh tests/check/if_hoist.co      # 单个测试
./tests/lit.sh tests/check/                 # 整个目录
./tests/lit.sh -j4 tests/                   # 并行全量
./tests/lit.sh tests/amdgpu/                # AMDGPU/HIP 相关测试
```

测试目录：`tests/check/`（语义检查/拒绝用例）、`tests/parse/`、`tests/infer/`、`tests/norm/`、`tests/gpu/`、`tests/amdgpu/`、`tests/cpu/`、`tests/pp/`、`tests/cli/`、`tests/standalone/` 等。

## 5. 其他工具入口

| 工具 | 用途 |
|------|------|
| `./copp` | 独立预处理器（等价于 `choreo -E`），读取 `.co` 做宏/条件预处理 |
| `tools/co-py/` | Python 绑定：`make co-py` 构建，`import croq` 直接构建 AST 并驱动编译管线 |
| `tools/co-web/` | WASM 版编译器，供浏览器 Playground 使用 |
| `tools/coir/` | MLIR IR 工具链：`.co → coir-gen → CoIR MLIR → coir-opt → coir-codegen → C++` |
| `tools/sdk/` | SDK 头与库 |

备注：仓库 README 中提到的 `scripts/run_co_auto_gpu.sh` 在当前代码基线中不存在，端到端请使用 `-gs` 生成的脚本或测试目录中的 `lit.sh`。
