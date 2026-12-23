# HIP 后端使用指南（`-t hip`）

本文说明如何用 Croqtile 编译器生成 HIP 代码，以及如何端到端编译/运行。HIP 后端位于 `lib/Target/AMDGPU/`，目标名为 `hip`，当前为**实验性**支持（`PlanCodeGenStages()` 会打印 `warning: AMDGPU target is experimental and not yet fully supported.`）。

## 1. 环境准备

HIP 目标需要 ROCm 平台（或 ROCm 兼容的国产加速卡工具链，见第 7 节 DCU 说明）。

| 依赖 | 默认路径 | 覆盖方式 |
|------|----------|----------|
| ROCm 安装目录 | `/opt/rocm` | 环境变量 `ROCM_HOME`；CMake 变量 `-DDEFAULT_ROCM_HOME=<path>` |
| `hipcc` 编译器 | `${ROCM_HOME}/bin/hipcc` | 通过 `ROCM_HOME` 间接指定 |
| 内核驱动 | `amdgpu-dkms` | 需与 ROCm 用户态版本匹配 |

其他要求：

- 用户在 `render` 和 `video` 组中；
- `/etc/security/limits.conf` 中 `memlock` 为 `unlimited`（HSA 需要；生成脚本也会尝试 `ulimit -l unlimited`）；
- 当前后端支持的架构（`lib/Target/AMDGPU/hip_target.cpp:44-49`）：
  - `gfx1030` —— AMD RDNA 2（Navi 21），默认架构
  - `gfx1100` —— AMD RDNA 3（Navi 31）

### CMake 自动探测逻辑

`CMakeLists.txt:439-500`：

1. `ENABLE_HIP` 默认 `ON`；若 `CROQ_TARGET` 未包含 AMDGPU 后端（`CROQ_TARGET_AMDGPU=OFF`），强制关闭。
2. 候选 ROCm 目录：优先环境变量 `ROCM_HOME`，否则 `DEFAULT_ROCM_HOME`（默认 `/opt/rocm`）。
3. 有效性检查：存在 `<ROOT>/bin/hipcc` **且** `<ROOT>/include/hip/hip_runtime.h`。
4. 未找到有效 ROCm 时自动关闭 `ENABLE_HIP`（configure 日志出现 `No valid ROCm found. Auto-disabling ENABLE_HIP.`）。
5. 找到后打印 `ENABLE_HIP = ON`、`Using ROCm from: <path>` 与 `HIP version: X.Y`。

## 2. 构建

```bash
# 方式 A：默认构建（CROQ_TARGET=all，包含 amdgpu 后端）
make

# 方式 B：只构建 HIP 后端（更快）
make CROQ_TARGET=amdgpu        # 或 make CROQ_TARGET=hip

# 若 ROCm 不在 /opt/rocm，先设置环境变量再构建
export ROCM_HOME=/path/to/rocm
make
```

构建产物在仓库根目录：`./choreo`、`./copp`。

验证 HIP 目标是否可用：

```bash
./choreo --help-target                    # 查看已注册目标列表
./choreo -t hip -arch=gfx1030 --print-features   # 查看 HIP 支持的特性列表
```

如果 configure 时未检测到 ROCm，`hip` 后端不会被编进编译器，`-t hip` 会报 `Compile Target 'hip' is invalid. Compilation abort.`。

## 3. 生成 HIP 源码（只生成，不编译）

```bash
# 输出到 stdout
./choreo -t hip -arch=gfx1030 -es program.co

# 输出到文件
./choreo -t hip -arch=gfx1030 -es program.co -o program.hip.cpp
```

`-es` 对应 `OutputKind::TargetSourceCode`，走 `HIPCodeGen::EmitSource()`，只输出生成的 HIP/C++ 源码（含 device kernel、host 启动桩等），不调用 `hipcc`。可加 `-pa=PASS` / `-sa=PASS` / `-i` 等排查前端与 Pass 行为。

`-arch` 也可以写 `native` 自动探测本机架构（通过 `CHOREO_NATIVE_ARCH` 环境变量或编译运行一个 `hipGetDeviceProperties` 探针获取 `gcnArchName`，`hip_target.cpp:52-72`）。注意探测结果必须在 `SupportedArchs()` 列表内才会被采用。

## 4. 端到端编译与运行

### 4.1 生成工作脚本（推荐）

```bash
./choreo -t hip -arch=gfx1030 -gs program.co -o program.hip.result
bash program.hip.result --execute
```

`-gs` 对应 `OutputKind::ShellScript`，由 `HIPCodeGen::EmitScript()`（`lib/Target/AMDGPU/hip_codegen.cpp:2670`）生成 bash 脚本。脚本支持的动作：

| 动作 | 作用 |
|------|------|
| `--execute` | 编译、链接并运行生成的可执行文件 |
| `--compile-link` | 调用 `hipcc` 编译并链接为可执行文件（默认输出文件名；或 `-o` 指定的名字） |
| `--compile-module` | 调用 `hipcc -c` 只编译为目标文件 |

不传动作时打印用法。

脚本内部逻辑（`hip_codegen.cpp:2670-2772`）：

1. `ulimit -l unlimited 2>/dev/null || true`（HSA 锁页内存需要）。
2. 解析 `ROCM_HOME`：环境变量优先，其次编译期写入的 `__CHOREO_ROCM_DIR__`（若配置了），否则默认 `/opt/rocm`；找不到则报错退出。
3. 校验 `${ROCM_HOME}/bin/hipcc` 存在，设置 `HIPCC=${ROCM_HOME}/bin/hipcc`。
4. 创建临时构建目录，写入运行时头 `choreo.h`、`choreo_types.h`、`choreo_vec.h`（内容内嵌自 `runtime/` 模板）以及生成的 `__choreo_hip_<文件名>.hip` 源码。
5. 编译命令：
   ```bash
   # --compile-module
   ${HIPCC} -c --offload-arch=${amdgpu_arch} -std=c++17 -I<build_dir> <cc_file> -o <build_dir>/__choreo_hip_<name>.o

   # --compile-link
   ${HIPCC} --offload-arch=${amdgpu_arch} -std=c++17 -I<build_dir> <cc_file> -o <exe_file>

   # --execute
   先 --compile-link，再执行 <exe_file>
   ```
   其中 `amdgpu_arch` 来自 `-arch`（转小写）。

### 4.2 直接编译为对象 / 可执行文件

```bash
# 编译为目标对象（不链接），默认 a.o
./choreo -t hip -arch=gfx1030 -c program.co -o program.o

# 编译并链接为可执行文件（默认 a.out）
./choreo -t hip -arch=gfx1030 program.co -o program
```

这两种模式由 `HIPCodeGen::AfterVisitImpl()`（`hip_codegen.cpp:159-176`）走 `CompileWithScript()`（`hip_codegen.cpp:2774`）：把脚本写到编译目录的 `__choreo_hip_compile.sh`，然后 `bash <script> --compile-module|--compile-link 2>&1`。

> 注意：HIP 后端当前**不支持** `--lib`（`TargetLibrary`）模式，`HIPCodeGen::AfterVisitImpl()` 对未支持的 `OutputKind` 会触发 `choreo_unreachable`。

### 4.3 示例程序

`tests/amdgpu/end2end/add.co`：

```co
__co__ s32 [6, 64] ele_add(s32 [6, 64] lhs, s32 [6, 64] rhs) {
  s32[lhs.span] output;

  parallel p by 6, q by 64
    output.at(p, q) = lhs.at(p, q) + rhs.at(p, q);

  return output;
}

int main() {
  auto a = choreo::make_spandata<choreo::s32>(6, 64);
  // ...
}
```

运行：

```bash
./choreo -t hip -arch=gfx1030 -gs tests/amdgpu/end2end/add.co | bash -s -- --execute
```

## 5. HIP 后端的编译管线与支持范围

HIP 后端在公共语义 Pass 之后追加（`lib/Target/AMDGPU/hip_target.cpp:283-298`）：

```
CodegenPrepare → AMDGPUAdaptor
（PlanCodeGenStages）
AMDGPUAdaptor → HIPDMAPlan → MemUsageCheck → AssertSite → HIPCodeGen
```

主要能力与限制（来自 `hip_target.cpp` 与 `tests/amdgpu/`）：

- **支持的特性**（`SupportedFeatures`）：`DGMA`、`MEMALLOC`、`SLML`、`EVENT`、`BARRIER`、`FENCE`、`COOPERATIVE_LAUNCH`。
- **同步原语**：block 级 `__syncthreads()`，group/wave 级 `__builtin_amdgcn_wave_barrier()`。
- **默认优化级别**：3（`DefaultOptLevel`）；宿主编译器：`hipcc`（`HostCXXCompiler`）。
- **支持内联汇编**；支持 `seq_cst` fence（`__builtin_amdgcn_fence`）。
- **标量类型**：F64/F32/F16/BF16/S64/U64/S32/U32/S16/U16/S8/U8/BOOL。
- **原子操作**：支持 ADD/SUB/EXCH/MIN/MAX 等若干类型组合（见 `SupportedAtomicOps`）。
- **内存容量**：shared 64 KB（gfx1030）/ 128 KB（gfx1100）；local 1024 B；global 16 GB；对齐：local/shared 16 B、global 256 B；每 block 最大 1024 线程。
- **不支持/受限**：
  - `mma.*`（`tests/amdgpu/check/illegal_mma.co` 明确报错）；
  - `buffer.map`（`Documents/Documentation/buffer-map.md`：AMDGPU 拒绝，需改用 `dma.copy`）；
  - 异步 DMA 当前检查会拒绝（`tests/amdgpu/check/illegal_async_dma.co`）；
  - 无 swizzle 模式（`SupportedSwizzleModes` 为空集合），因此 TMA/swizzle 相关能力不可用；
  - 显式向量：部分 builtin/类型/带 mask 的访存受限（见 `tests/amdgpu/check/explicit_vector_*.co`）。
- 协作启动：gfx1030+ 生成 `hipLaunchCooperativeKernel`（见 `Documents/Documentation/cooperative-launch.md`）。

## 6. 测试

AMDGPU 测试位于 `tests/amdgpu/`：

- `tests/amdgpu/check/`：非法用法检查（`// RUN: not choreo -es -t hip -arch=gfx1030 %s 2>&1 | FileCheck %s`）
- `tests/amdgpu/codegen/`：HIP 代码生成检查（`// RUN: choreo -es -t hip -arch=gfx1030 %s ... | FileCheck %s`）
- `tests/amdgpu/end2end/`：端到端执行（`// REQUIRES: TARGET-AMDGPU`；`// RUN: choreo -gs %target %amdgpu_arch %s | bash -s -- --execute | FileCheck --match-full-lines %s`）

`tests/amdgpu/lit.cfg` 中的约定：

- 支持架构：`SUPPORTED_AMDGPU_TARGETS=(gfx1030 gfx1100)`；
- `%target` 展开为 `-t hip`，`%amdgpu_arch` 展开为 `-arch=native`；
- 硬件探测顺序：`amd-smi static --asic` → `/sys/class/kfd/kfd/topology/nodes/*/properties` → `rocminfo`，最终回退 `gfx1030`；
- 仅当检测到 AMD GPU 时设置 `TARGET-AMDGPU`，否则 end2end 用例被跳过。

运行：

```bash
./tests/lit.sh tests/amdgpu/
./tests/lit.sh tests/amdgpu/end2end/add.co
```

## 7. DCU / DTK 注意事项

本仓库代码中**没有**专门的 DCU（海光 DCU）后端或 `dtk`/`hygon` 相关分支；`dcu` 仅出现在仓库目录名 `croqtile-dcu` 中。DCU 软件栈 DTK 与 ROCm 同源，若其安装布局包含 `bin/hipcc` 与 `include/hip/hip_runtime.h`，可按以下方式接入：

```bash
# 构建期：让 CMake 找到 DTK/ROCm
export ROCM_HOME=/opt/hygon/dtk    # 或实际的 DTK 安装根目录
make CROQ_TARGET=amdgpu

# 运行期：生成脚本同样读取 ROCM_HOME
export ROCM_HOME=/opt/hygon/dtk
./choreo -t hip -arch=gfx1030 -gs program.co -o program.hip.result
bash program.hip.result --execute
```

需要注意的现状限制：

1. **架构白名单**：`AMDGPUTarget::SupportedArchs()`（`lib/Target/AMDGPU/hip_target.cpp:44-49`）仅注册了 `gfx1030` 与 `gfx1100`。传入其它架构（例如 DCU 的 CDNA 架构 `gfx906`/`gfx928`/`gfx936` 等）会在 `CCtx().AddArch()` 中触发 `choreo_unreachable`（`lib/context.hpp:790-791`）；`-arch=native` 探测结果不在白名单内时也不会生效。
2. **代码生成假设**：`GetMemCapacity()`（shared/local 容量）、`GetMaxThreadsPerBlock()`、向量寄存器宽度、原子能力等均按 gfx1030/gfx1100 写死或查表。
3. **驱动/用户态**：驱动需与工具链版本匹配；用户需在 `render`/`video` 组；`memlock` 需为 `unlimited`。

如果要在 DCU 上真正使用，通常需要修改 `lib/Target/AMDGPU/hip_target.cpp`（补充 `SupportedArchs()` 与对应的 `GetMemCapacity` 等表项），必要时调整 `HIPCodeGen` 中与 AMD 特定指令/同步相关的生成逻辑，然后重新构建验证。

## 8. 常见问题排查

| 现象 | 可能原因与处理 |
|------|----------------|
| configure 日志 `No valid ROCm found. Auto-disabling ENABLE_HIP.` | `ROCM_HOME` 指向错误，或缺少 `bin/hipcc` / `include/hip/hip_runtime.h`。确认路径后重新 `make clean && make` |
| `Compile Target 'hip' is invalid.` | 编译时未启用 HIP 后端；检查 `CROQ_TARGET` 是否包含 `amdgpu`/`hip`，以及 `ENABLE_HIP` 是否被关闭 |
| 脚本报 `failed to find the ROCm installation.` | 运行脚本时 `ROCM_HOME` 未设置且 `/opt/rocm` 不存在；导出 `ROCM_HOME` 后重跑 |
| 脚本报 `failed to find hipcc in .../bin.` | `ROCM_HOME` 路径不含 `bin/hipcc` |
| `-arch=<x> is not supported by target 'hip'` | 使用了不在白名单的架构；当前仅 `gfx1030`/`gfx1100` |
| 运行时 HSA 内存锁页失败 | 检查 `ulimit -l`、`/etc/security/limits.conf` 的 `memlock`，以及用户组 |
| 编译器输出 experimental 警告 | 正常现象，HIP 后端目前标记为实验性 |
