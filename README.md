## Calcit Paint

在线源码浏览：<a href="https://repo.calcit-lang.org/calcit-viewer/?repo=calcit-lang/calcit-paint" target="_blank" rel="noopener noreferrer">Calcit Viewer</a>

正式版 **0.2.28** 配对正式 Calcit **0.66.0**（已发布 **0.2.27** 配对预发布 Calcit **0.66.0-rc.1**，已发布 **0.2.26** 配对预发布 Calcit **0.65.0-rc.1**，已发布 **0.2.25** 配对正式 Calcit **0.64.0**，已发布 **0.2.24** 配对预发布 Calcit **0.62.0-alpha.5**，已发布 **0.2.23** 配对 0.60.1，已发布 **0.2.22** 配对 0.58.2，已发布 **0.2.21** 配对 0.58.1，已发布 **0.2.20** 配对 0.58.0，**0.2.19** 配对 0.57.0，**0.2.18** 配对 0.53.0，**0.2.17** 配对 0.52.0，**0.2.16** 配对 0.45.1）。下游升级后需重新构建对应平台的
Paint 原生库。共享 `calcit_native_ffi` 仍为 0.1.3，buffer/blocking ABI 使用 v1。
release 构建保留符号，以避免 macOS 27.2 / Rust 1.94 下观察到的动态库加载失败；文件体积可能增加。

文字测量接口保留调用方的参数 Map 值类型，字段仍由原生测量接口校验。
typed 入口继续使用具名 `PaintEvent`，兼容解码入口接收外部 Enum。 外部事件的既有开放解码会产生 `W_RUNTIME_TYPE_PREDICATE`；启用 `--deny-migration-warnings` 时该检查会阻断。
场景格式、事件载荷和 Rust 绘制逻辑沿用原合同。

Skia 已升级至 0.157.0，包含上游对新版 Apple Clang 绑定的修复。macOS 27 上若
Rust 1.94 构建的动态库报 `mis-aligned LINKEDIT string pool`，可升级 Rust，或执行
`CARGO_PROFILE_RELEASE_STRIP=none ./build.sh` 后重新加载；该错误另由
[Rust 的符号裁剪问题](https://github.com/rust-lang/rust/issues/157750) 跟踪。
本机以 Rust 1.94（禁用裁剪）和 1.100.0 各验证动态库加载及单帧画布；这不代表所有
macOS SDK 和 Rust 组合均已验证。

### 历史 0.2.11 / Calcit 0.34.0

当时的候选模块与 Cargo 元数据同步为 `0.2.11`，配对正式 Calcit `0.34.0`。
下游须同步工具链，并重新构建对应原生库；共享 `calcit_native_ffi` 保持 `0.1.3`，
buffer/blocking 协议仍为 v1。本次仅规范 Calcit 类型声明，保持 Rust renderer、事件合同、
场景格式与原测试；候选不等于已发布 tag，本轮不发布 crates.io 或 GitHub Release。

沿用精确正式 Action tag、原 Rust、类型、文档、离屏渲染及正反 blocking smoke 门禁。
剪贴板 smoke 仅在 Linux/Xvfb CI 运行；自动 smoke 不代表完整桌面交互或跨平台验收。
本机 macOS SDK 27.2 的源码回退构建仍受 [Skia 绑定问题](https://github.com/rust-skia/rust-skia/issues/1331)
影响；未修改的 main 与本候选均复现。原 Linux/Xvfb 全部门禁已通过，macOS 源码构建仍需跟进上游。
开放场景数据与原 raw 回调仍保持真实边界，typed 事件入口继续使用既有 `PaintEvent`，
不以不完整 union 或强转替代递归场景协议。

Calcit 0.32.0 的 native `identical?` 对容器采用身份比较；需要结构值比较的消费者应使用 `=`。
以下保留历史迁移说明。

Historical user impact: candidate module and Cargo metadata `0.2.11` pair with
Calcit `0.34.0`; rebuild the matching native library. Shared `calcit_native_ffi`
remains `0.1.3` with buffer/blocking ABI v1. Canonicalize Calcit declarations
while preserving renderer, event/scene contracts and original tests. Raw scene
boundaries and the existing typed PaintEvent entry remain distinct; no incomplete
union or cast is introduced. No crates.io publication or GitHub Release.
Local macOS SDK 27.2 source-fallback builds reproduce the upstream Skia binding
issue linked above on both unchanged main and this candidate. Original Linux/Xvfb
gates pass; macOS source-build support remains unresolved.
Earlier migration notes below remain historical.

> Skia-backed 2D renderer and experimental Creative Art toolkit for Calcit.
> 基于 Skia 的 Calcit 2D 渲染器与实验性 Creative Art 工具。

The `0.1.0` milestone targets a complete, runnable Creative Art workflow:
deterministic scene generation, interactive regeneration and animation, and
explicit PNG export. It deliberately does not promise a polished general-purpose
desktop application framework; that broader product layer belongs to a later
major milestone.

`0.1.0` milestone 聚焦一条完整可运行的 Creative Art 工作流：确定性场景生成、交互式
重新生成与动画，以及显式 PNG 导出。本阶段不承诺完善的通用桌面应用框架；更广泛的产品层
留到后续大版本。

This preview adds no Rust/native API: it deliberately composes the existing
public Calcit Paint API. / 本预览不新增 Rust/native API，而是有意组合现有公开 Calcit
Paint API 完成纵向样例。

SVG is intentionally not a public `0.1.0` scene node. The reproducible
[SVG asset research](docs/svg-assets-research.md) confirms that Skia can render
local SVG content, while documenting the remaining diagnostic, sizing, cache,
and binary-build constraints. / SVG 有意不作为 `0.1.0` 的公开 scene node；可复验的
[SVG 资源调研](docs/svg-assets-research.md)确认 Skia 能绘制本地 SVG，同时记录诊断、
尺寸、缓存与二进制构建方面仍需解决的约束。

### 历史工具链迁移 / Historical toolchain migrations

本轮源码维护迁移十五处普通源码及一处附带示例的旧调用：UI scene Map 合并使用 `.merge`，字符串和诊断列表
长度使用 `.len`。可选字段省略、覆盖顺序、Unicode scalar 选择索引及原断言均不变；
公开 scene/PaintEvent schema、Rust renderer、FFI/ABI、剪贴板和对话框行为不改。
保留原 Rust、文档、附带测试、离屏和正反 blocking smoke 门禁，不新增检查脚本或预算。
不修改模块版本、不移动旧 tag、不创建 GitHub Release 或发布 crates.io。

使用者影响：候选模块 `0.2.8` 改为配对 Calcit 正式版 `0.31.0`：无障碍文本替换中的 `slice` 显式终点改用
`Option :some`，切到末尾时省略终点（calcit-lang/calcit#2213）。
下游须重新解析并构建对应 native 源码，不能复用旧版本 dylib。
本 patch 只收紧显式 `CALCIT_PAINT_SMOKE_ONCE` 模式：必须成功绘制并交换首帧，
初始化、场景绘制、buffer swap 或 callback 失败均返回错误；未完成成功帧也不再报告成功（#128）。
未设置该变量的正常交互模式保持既有行为，公开 scene/callback 和 C-safe ABI 不改。
Linux CI 覆盖不等于完整跨平台兼容承诺。旧 tag 均不移动，Rust crate 元数据同步为 `0.2.8`，
但不发布 crates.io；模块只发布 annotated Git tag，不创建会触发 crates.io 的 GitHub Release（见 #105）。
原有 typed callback 仍检查
真实 wire Enum、使用闭合 `PaintEvent`，handler 在副作用之后返回 Unit。
仍需构建本机 dylib；不新增 JS/WASM 或前端 COS/CDN 部署。

Historical migration note: candidate module `0.2.8` paired with Calcit `0.31.0`:
accessibility text replacement passes `slice` endpoints as `Option :some` and omits
the endpoint when slicing to the end (calcit-lang/calcit#2213).
Rebuild the native library from the matching source; do not reuse an older dylib.
Only explicit `CALCIT_PAINT_SMOKE_ONCE` mode is tightened: success requires a
drawn and swapped first frame; initialization, drawing, swap and callback errors
propagate, and exiting without a successful frame fails (#128). Normal interactive
behavior without that variable, scene/callback contracts and the C-safe ABI stay
unchanged. Linux CI is not a complete cross-platform compatibility claim.
Old tags stay unchanged. Rust crate metadata becomes `0.2.8` without publishing
to crates.io. Module releases use annotated Git tags only, not GitHub Releases
that would trigger crates.io (see #105). The renderer and public ABI stay unchanged, as do
the checked wire Enum, closed `PaintEvent` decoder and Unit-returning handlers.
Build the native dylib first;
no JS/WASM backend or frontend COS/CDN deployment is introduced.

同时退役 #103 中保留的空 Map 合并规避：三个 UI builder 使用公开
`.merge` 替代内部 `&merge` 及旧前缀调用，可选字段省略与右侧覆盖顺序不变；不再使用同样已弃用的 `merge-dynamic`。
Option 接收者方法已在此前恢复，本轮不新增改写规则或强转。开放 scene Map
与旧 callback 的 11 项动态类型仍需人工评审，不能把通过门禁称为零类型债务。

The three UI builders now use public `.merge` instead of internal
`&merge` or prefix calls, retiring the empty-map workaround tracked in #103. Optional-field
omission and right-hand overwrite order stay unchanged; deprecated `merge-dynamic`
is not used. The 11 dynamic type
findings in open scene maps and legacy callbacks remain review boundaries;
passing the gates is not a claim of zero type debt.

测试与 SVG research workflow 从同一 `deps.cirru` 选择 CLI；测试 CI 采用完整 strict
workflow，检查全部定义并保留原附带断言、cookbook、离屏 PNG 和 blocking canvas 验收。
不增加 checker、改写规则、Dynamic/unsafe 或预算豁免。

Both test and SVG research workflows select the CLI from `deps.cirru`. Test CI
uses complete strict verification and checks every definition, retaining attached
assertions, cookbook, offscreen PNG and blocking canvas smoke tests. No checker,
rewrite rule, Dynamic/unsafe boundary or budget waiver is added.

SVG research 的 Linux/Xvfb CI 显式选择 `svg-research,skia-safe/x11`，并测试 X11
窗口。默认构建不启用 SVG 或额外 X11 feature，其他平台配置不变；不把需要完整源码
fallback 的任意 feature 组合称为都有预编译包。

### Historical scaffold plans / 历史 scaffold

`docs/architectures/` 中 12 份计划保留为历史设计输入，不是受支持的 0.32.0 重放入口。
其中的定义已落地到当前 Snapshot，部分计划仍含旧类型或占位内容；当前 CI 和工具不读取它们。
现行合同以官方 `query schema` / `query def`、实现及运行测试为准，不从旧计划推断当前行为。

### Usages / 使用方式

It runs [Calcit](https://github.com/calcit-lang/calcit) and is driven by the canonical `calcit.cirru` Snapshot source.

项目直接运行 [Calcit](https://github.com/calcit-lang/calcit)，并以规范的
`calcit.cirru` Snapshot 作为源码。默认入口启动 Creative Art Preview；原来的综合 API
场景仍保留在 `calcit-paint.main`，作为能力参考与回归覆盖。

```bash
./build.sh
calcit ./calcit.cirru
```

In the Creative Art window, click or press `R` to regenerate from the next
deterministic seed, press Space to pause/resume animation, press `P` to write
`creative-art.png`, and press `Q` to close. Startup does not write files.

在 Creative Art 窗口中，点击或按 `R` 会使用下一个确定性 seed 重新生成；空格用于暂停/
继续动画；`P` 显式写出 `creative-art.png`；`Q` 关闭窗口。启动本身不会写文件。

The same seed and time produce byte-identical PNG output in one environment.
Run the CI-backed non-interactive proof with:

相同 seed 与 time 在同一环境中会产生字节完全一致的 PNG。可运行受 CI 覆盖的非交互验证：

```bash
./scripts/check-creative-art.sh
```

For focused, copyable, and CI-checked examples, start with the
[executable cookbook](docs/cookbook.md). It provides the shortest path for
basic scenes, interaction, typed events, accessibility, offscreen PNGs, and
an Agent repair loop; the Creative Art entry is the product preview, while
`calcit-paint.main` remains the integrated API reference.

如需聚焦、可复制且受 CI 检查的示例，请从[可执行场景手册](docs/cookbook.md)开始。
它提供基础场景、交互、强类型事件、无障碍、离屏 PNG 和 Agent 修复闭环的最短路径；
Creative Art 入口是产品预览，`calcit-paint.main` 则继续作为综合 API 参考。

Available APIs:

```cirru.no-check
calcit-paint.core/push-drawing-data! |reset-canvas! nil

calcit-paint.core/push-drawing-data! |render-canvas! shape-data

calcit-paint.core/measure-text! text-options

calcit-paint.core/measure-paragraph! paragraph-options

calcit-paint.core/validate-scene scene-data

calcit-paint.core/validate-scene-structured scene-data

calcit-paint.core/render-to-png! offscreen-options

calcit-paint.core/request-frame!

calcit-paint.core/focus! |focus-id

calcit-paint.core/focused? |focus-id

calcit-paint.core/blur!

calcit-paint.core/write-clipboard-text! "|Calcit Paint clipboard / 剪贴板"

calcit-paint.core/read-clipboard-text!

calcit-paint.core/open-file-dialog! file-dialog-options

calcit-paint.core/save-file-dialog! file-dialog-options

calcit-paint.core/launch-canvas-with-options!

calcit-paint.core/launch-canvas-typed!

calcit-paint.core/set-window-title!

calcit-paint.core/request-window-size!

calcit-paint.core/close-window!

calcit-paint.core/launch-canvas! $ fn (event) (println "|rendering to canvas...") &unit
```

### Native FFI / 原生 FFI

### Accessibility-ready lifecycle / 为可访问性准备的生命周期

Paint creates its native window, OpenGL context, and Skia surface from winit's
`resumed` lifecycle callback. The window stays invisible until that environment
is ready, preserving the required pre-display installation point for platform
accessibility adapters. Interactive scene nodes can expose explicit semantic
metadata through their `:accessibility` map.

Paint 会在 winit 的 `resumed` 生命周期回调中创建原生窗口、OpenGL context 与 Skia
surface。窗口会在这些环境就绪前保持不可见，从而为平台可访问性 adapter 保留首次显示前的
安装点。交互 scene node 可通过 `:accessibility` map 显式提供语义元数据。

The C-safe buffer-v1 and blocking-callback descriptors, ownership rules, Cirru
EDN transport, and adapters are provided by
[`calcit_native_ffi`](https://github.com/calcit-lang/calcit-native-ffi). Paint
keeps ownership of the Skia/winit event loop, rendering state, shape decoding,
and callback scheduling. The module tracks `calcit_native_ffi 0.1.3`; buffer
and blocking-callback protocols remain at v1. The published `0.2.6` module
declares Calcit `0.30.0`; current source follows `deps.cirru`
(`0.66.0` in this migration).

C-safe buffer-v1/blocking-callback descriptor、ownership 规则、Cirru EDN
transport 与 adapter 由
[`calcit_native_ffi`](https://github.com/calcit-lang/calcit-native-ffi) 统一维护。
Paint 仍负责 Skia/winit 事件循环、绘制状态、shape 解析和回调调度；
模块当前使用 `calcit_native_ffi 0.1.3`，buffer 与 blocking-callback protocol
均继续保持 v1；已发布的 `0.2.6` 模块声明 Calcit `0.30.0`，当前源码以
`deps.cirru` 为准（本轮为正式版 `0.66.0`）。

A custom mirror may be used for Skia binaries when it is known to be healthy:

```bash
export SKIA_BINARIES_URL=https://cdn.tiye.me/skia-binaries/{tag}/skia-binaries-{key}.tar.gz
```

If the mirror is unavailable, unset `SKIA_BINARIES_URL` to use rust-skia's
official GitHub release assets. CI deliberately leaves this variable unset.

只在镜像站可用时设置 `SKIA_BINARIES_URL`；镜像异常时取消该变量，
回退到 rust-skia 的 GitHub Release 产物。CI 不设置该变量。

#### Getting the native dylib / 获取原生 dylib

Paint ships as a Calcit module plus a native `cdylib` (`libcalcit_paint.dylib`
on macOS, `libcalcit_paint.so` on Linux, or `calcit_paint.dll` on Windows).
Install the module with `caps add calcit-lang/calcit-paint@<tag>` and run `caps`.
When a module contains `build.sh`, `caps` copies it into a cached realization
directory, runs `build.sh`, requires output under `dylibs/`, and records a
`.calcit-native.cirru` receipt keyed by module, commit, and Calcit version;
repeated runs reuse the cached realization. The from-source path is the
repository's `./build.sh`, which installs `dylibs/libcalcit_paint.dylib` or
`dylibs/libcalcit_paint.so`; on Windows Rust omits the `lib` prefix, so
`build.sh` renames the built `calcit_paint.dll` to `dylibs/libcalcit_paint.dll`
to match the resolver. Runtime resolution goes through
`calcit-paint.util/get-dylib-path`, which joins the module directory with
`/dylibs/libcalcit_paint` and the platform extension. Per-platform system
libraries: Linux needs `libfontconfig1-dev`, `libfreetype6-dev`, and a
GL/X11/Wayland stack, while macOS and Windows use system frameworks. There is no
prebuilt cross-platform artifact yet; see #105.

Paint 以 Calcit 模块加原生 `cdylib` 的形式发布（macOS 为 `libcalcit_paint.dylib`、
Linux 为 `libcalcit_paint.so`、Windows 为 `calcit_paint.dll`）。用
`caps add calcit-lang/calcit-paint@<tag>` 安装模块并运行 `caps`：当模块包含
`build.sh` 时，`caps` 会把它复制到缓存的 realization 目录、执行 `build.sh`、要求
`dylibs/` 下有产物，并写入按 module/commit/Calcit 版本索引的 `.calcit-native.cirru`
receipt；重复运行会复用缓存。源码路径是仓库的 `./build.sh`，安装
`dylibs/libcalcit_paint.dylib` 或 `dylibs/libcalcit_paint.so`；Windows 上 Rust 产物省略
`lib` 前缀，因此 `build.sh` 会把 `calcit_paint.dll` 重命名为
`dylibs/libcalcit_paint.dll` 以匹配解析逻辑。运行期解析由
`calcit-paint.util/get-dylib-path` 完成，它把模块目录与 `/dylibs/libcalcit_paint` 以及
平台扩展名拼接。各平台系统库：Linux 需要 `libfontconfig1-dev`、`libfreetype6-dev` 以及
GL/X11/Wayland 栈，macOS 与 Windows 使用系统框架。目前尚无跨平台预编译产物；见 #105。

### Shapes

Position represented with `[] x y`. Color with `[] h s l a?`.
位置使用 `[] x y`，颜色使用 `[] h s l a?`。

Drawing is backed by Skia and uses logical pixels. Shape maps support the
following primitives and containers:

绘制由 Skia 完成，坐标单位为逻辑像素。shape map 支持下列图元与容器。

#### Paint, gradients, and strokes / Paint、渐变与描边

`rectangle`, `rounded-rect`, `circle`, `ellipse`, `arc`, `ops`, and
`touch-area` accept a `:fill` paint map and a `:stroke` style map. `polyline`
accepts `:stroke`. Solid paint, linear gradients, and radial gradients share
the same paint schema, so gradients can be used for either fill or stroke.

`rectangle`、`rounded-rect`、`circle`、`ellipse`、`arc`、`ops` 和
`touch-area` 可使用 `:fill` paint map 与 `:stroke` style map；`polyline`
可使用 `:stroke`。纯色、线性渐变和径向渐变共用同一套 paint schema，因此填充和
描边都可以使用渐变。

```cirru
{} (:type :rounded-rect)
  :position $ [] 40 40
  :width 220
  :height 80
  :radius 16
  :fill $ {} (:type :linear-gradient)
    :from $ [] 40 40
    :to $ [] 260 120
    :stops $ []
      [] 0 $ [] 16 90 60
      [] 0.5 $ [] 330 85 62
      [] 1 $ [] 210 85 55
```

```cirru
{} (:type :circle)
  :position $ [] 360 90
  :radius 55
  :fill $ {} (:type :radial-gradient)
    :center $ [] 342 72
    :radius 72
    :stops $ []
      [] 0 $ [] 52 95 72
      [] 0.55 $ [] 18 90 58
      [] 1 $ [] 348 85 42
```

Use `:type :solid` when a structured solid paint is useful. Stroke options are
`:width`, `:cap` (`:butt`, `:round`, `:square`), `:join` (`:miter`, `:round`,
`:bevel`), `:miter-limit`, `:dash`, and `:dash-offset`.

需要结构化纯色 paint 时使用 `:type :solid`。描边可配置 `:width`、`:cap`
（`:butt`、`:round`、`:square`）、`:join`（`:miter`、`:round`、`:bevel`）、
`:miter-limit`、`:dash` 和 `:dash-offset`。

```cirru
{} (:type :rectangle)
  :position $ [] 40 160
  :width 220
  :height 70
  :stroke $ {}
    :paint $ {} (:type :solid)
      :color $ [] 192 90 68
    :width 5
    :cap :round
    :join :miter
    :miter-limit 6
    :dash $ [] 14 8
    :dash-offset 3
```

Gradient stops must contain at least two entries, use offsets in `[0, 1]`, and
be strictly increasing. Linear-gradient endpoints must differ; radial radius
and every dash interval must be positive. A dash list must be non-empty and
contain an even number of intervals. Invalid values are rejected with a field-
specific error.

渐变至少需要两个 stop，offset 必须位于 `[0, 1]` 且严格递增；线性渐变的两个端点
不能相同，径向渐变半径与每段 dash 长度必须为正数；dash 列表不能为空且长度必须为
偶数。非法值会返回指向具体字段的错误。

Legacy `:fill-color`, `:line-color`, and `:line-width` remain supported. The
legacy `polyline` fields `:color`, `:width`, `:cap`, and `:join` also remain
supported. Do not mix a legacy form with its structured replacement on the same
shape.

旧版 `:fill-color`、`:line-color`、`:line-width` 继续兼容；`polyline` 的
`:color`、`:width`、`:cap`、`:join` 也继续兼容。同一个 shape 上不要混用旧字段与
对应的新结构。

Gradient shaders and dash path effects are cached by their complete immutable
descriptions. Reusing the same description reuses the Skia object; changing any
coordinate, stop, color, radius, interval, or offset produces a different cache
key. Each cache is capped at 256 entries and is cleared when that bound is
reached.

渐变 shader 与 dash path effect 会按完整、不可变的描述缓存。描述相同就复用 Skia
对象；任意坐标、stop、颜色、半径、interval 或 offset 改变都会产生新的缓存 key。
每个缓存最多保留 256 项，到达上限后整体清空。

#### Blend layers / 混合图层

Use a `blend` container to composite all of its children as one Skia layer
against the existing backdrop. Supported modes are `:src-over`, `:multiply`,
`:screen`, `:overlay`, `:darken`, `:lighten`, `:difference`, `:exclusion`, and
`:plus`.

使用 `blend` 容器可将所有 children 作为一个 Skia 图层，与已有背景进行合成。支持
`:src-over`、`:multiply`、`:screen`、`:overlay`、`:darken`、`:lighten`、
`:difference`、`:exclusion` 和 `:plus`。

```cirru
{} (:type :blend) (:mode :multiply)
  :children $ [] $ {} (:type :circle)
    :position $ [] 360 210
    :radius 48
    :fill-color $ [] 215 90 60
```

#### Compositing effects / 合成效果

`drop-shadow`, `blur`, and `color-filter` composite their `:children` through
one Skia offscreen layer. They are visual-only containers: child pointer,
keyboard, focus, and accessibility behavior is unchanged. The initial API
intentionally provides content blur rather than backdrop blur, and does not
expose an unbounded arbitrary Skia filter graph.

`drop-shadow` needs finite `:dx` / `:dy`, non-negative `:sigma-x` /
`:sigma-y`, and a Paint HSL(A) `:color`. `blur` needs non-negative
`:sigma-x` / `:sigma-y`. `color-filter` needs `:matrix`, a row-major list of
exactly 20 finite RGBA matrix coefficients. All three accept `:children`.

`drop-shadow`、`blur` 和 `color-filter` 会通过一个 Skia 离屏图层合成自己的
`:children`。它们仅改变视觉效果，不改变子节点的指针、键盘、焦点或无障碍语义。首版
刻意只提供内容模糊，不提供 backdrop blur，也不暴露无限制的任意 Skia filter graph。

`drop-shadow` 需要有限的 `:dx` / `:dy`、非负 `:sigma-x` / `:sigma-y`，以及 Paint
HSL(A) `:color`；`blur` 需要非负 `:sigma-x` / `:sigma-y`；`color-filter` 需要
`:matrix`，即恰好 20 个有限 RGBA 行主序矩阵系数。三者都接受 `:children`。

```cirru
{} (:type :drop-shadow) (:dx 8) (:dy 7) (:sigma-x 3) (:sigma-y 3)
  :color $ [] 230 40 18 0.72
  :children $ [] $ {} (:type :rounded-rect) (:radius 14)
    :position $ [] 80 80
    :width 110
    :height 58
    :fill-color $ [] 200 72 52

{} (:type :blur) (:sigma-x 3) (:sigma-y 3)
  :children $ [] $ {} (:type :circle)
    :position $ [] 250 108
    :radius 30
    :fill-color $ [] 45 88 60

{} (:type :color-filter)
  :matrix $ [] 0.213 0.715 0.072 0 0 0.213 0.715 0.072 0 0 0.213 0.715 0.072 0 0 0 0 0 1 0
  :children $ [] $ {} (:type :circle)
    :position $ [] 350 108
    :radius 30
    :fill-color $ [] 315 88 62
```

The retained `calcit-paint.main/render!` API gallery shows all three effects.
Effects inside `cached-group` are rendered into its declared local raster
surface, so pixels beyond that cache surface are intentionally clipped; provide
enough cache bounds for blur and shadow spread. `render-to-png` uses the same
renderer and preserves the same effect behavior.

保留的 `calcit-paint.main/render!` API gallery 展示三种效果。`cached-group` 内的
效果会渲染到其声明的本地 raster surface 中，因此超出 cache surface 的像素会按约定裁切；
请为阴影与模糊扩散预留足够的 cache 边界。`render-to-png` 使用同一渲染器，保留相同的效果行为。

- Rect, using `rect` or `rectangle`:

```rust
rect {
  position: Vec2,
  width: f32,
  height: f32,
  line_style: Option<StrokeStyle>,
  fill_style: Option<PaintSource>,
},
```

- Group, using `group`

```rust
Group {
  position: Vec2,
  children: Vec<Shape>,
},
```

- Circle, using `circle`

```rust
Circle {
  position: Vec2,
  radius: f32,
  line_style: Option<StrokeStyle>,
  fill_style: Option<PaintSource>,
},
```

- Rounded rect, using `rounded-rect` or `rounded-rectangle`. Use `radius` for
  both axes, or `radius-x` and `radius-y` independently:

```cirru
{} (:type :rounded-rect)
  :position $ [] 20 20
  :width 120
  :height 60
  :radius 16
  :fill-color $ [] 210 70 55
```

- Ellipse, using `ellipse`, with `radius-x` and `radius-y`.

- Arc, using `arc`. Angles are in degrees; positive sweep is clockwise.
  `use-center? true` draws a wedge:

```cirru
{} (:type :arc)
  :position $ [] 200 120
  :radius-x 80
  :radius-y 40
  :start-angle 190
  :sweep-angle 160
  :use-center? false
  :line-color $ [] 120 80 70
  :line-width 4
```

#### Text layout / 文本排版

`text` accepts the required `:text`, `:position`, `:size`, `:color`, and
`:align` fields, plus the following optional text-layout fields. The default
behaviour is compatible with existing text shapes: a 400-weight, upright,
platform-default font is drawn with `:alphabetic` baseline.

`text` 需要 `:text`、`:position`、`:size`、`:color` 和 `:align`；还支持以下可选
排版字段。缺省行为与旧 text shape 兼容：使用平台默认字体、400 字重、常规样式，并以
`:alphabetic` 基线绘制。

| Field / 字段 | Values / 取值 | Default / 默认值 |
| --- | --- | --- |
| `:font-family` | Font-family string / 字体族字符串 | System default / 系统默认字体 |
| `:font-file` | Font file path, resolved through the resource root / 字体文件路径，经 resource root 解析 | None / 无 |
| `:weight` | Integer from `100` to `900` / `100` 至 `900` 的整数 | `400` |
| `:style` | `:normal`, `:italic` | `:normal` |
| `:baseline` | `:alphabetic`, `:top`, `:middle`, `:bottom` | `:alphabetic` |
| `:align` | `:left`, `:center`, `:right` | Required / 必填 |
| `:lang` | BCP47 language tag string / BCP47 语言标签字符串 | None / 无 |

```cirru.no-check
{} (:type :text) (:text "|Bold italic · top")
  :position $ [] 530 110
  :color $ [] 42 90 92
  :size 24
  :font-family |monospace
  :weight 700
  :style :italic
  :baseline :top
  :align :left
```

`position` is the selected alignment anchor on the selected baseline. Thus
`:top`, `:middle`, and `:bottom` keep those respective visual locations stable;
`:alphabetic` preserves Skia's traditional text origin. A requested font family
that is not installed is not an error: Skia falls back to the platform default
while retaining the requested weight and style as closely as available.
Individual characters missing from the resolved face (for example CJK or Arabic
in a Latin font) are rendered with an installed fallback typeface when an
installed fallback matches; alignment and `measure-text!` accounting include
those fallback runs. Characters with no matching installed fallback keep the
primary face and may still show a tofu box. Optional `:lang` supplies a BCP47
tag that is passed to Skia's fallback lookup, so shared Han characters resolve to
the requested script variant. Optional `:font-file` loads a typeface directly
from a file (resolved through the resource root) and uses it as the primary face;
a missing or undecodable file logs a diagnostic and falls back to the
family/default resolution. `:font-file` applies to single-line `:text` and
`measure-text!`; `:paragraph` keeps family-based layout.

`position` 是所选对齐方式和基线的锚点。`:top`、`:middle`、`:bottom` 会稳定对应的
视觉位置；`:alphabetic` 则保持 Skia 传统的文字原点。若请求的字体族未安装，不会报错：
Skia 会回退到平台默认字体，并尽可能保留请求的字重和样式。若某个字符在解析出的字体中缺失
（例如拉丁字体中的中日韩或阿拉伯字符），在有已安装 fallback 匹配时会改用该字体渲染，而不是
显示方框；对齐与 `measure-text!` 会把 fallback run 一并计入。若系统中没有匹配的 fallback，
字符仍使用主字体，可能显示方框。可选 `:lang` 提供 BCP47 标签并传入 Skia 的 fallback 查询，
从而让共享汉字解析到请求的文字变体。可选 `:font-file` 会直接从文件加载 typeface（经
resource root 解析）作为主字体；文件缺失或无法解码时会记录诊断并回退到字体族/默认解析。
`:font-file` 适用于单行 `:text` 与 `measure-text!`；`:paragraph` 仍使用字体族布局。

Weights must be integral values in the inclusive `100..900` range; unknown
styles or baselines are rejected with field-specific errors. For compatibility,
legacy numeric string weights such as `|300` are also accepted, but new code
should use numbers.

字重必须是 `100..900`（含边界）范围的整数；未知样式或基线会返回指向字段的错误。为
兼容旧代码，`|300` 这样的数字字符串字重仍可用；新代码应使用数字。

`calcit-paint.core/measure-text!` measures text without drawing it. It accepts a
map with `:text`, `:size`, and the same optional font fields above, and returns
an EDN map with `:width`, `:height`, `:line-height`, `:ascent`, `:descent`,
`:leading`, and `:baseline`. `:baseline` is the distance from the line box top
to the alphabetic baseline; an empty string has zero width and retains its font
line metrics.

`calcit-paint.core/measure-text!` 可在不绘制时测量文本。它接收包含 `:text`、`:size`
及上述可选字体字段的 map，返回带有 `:width`、`:height`、`:line-height`、`:ascent`、
`:descent`、`:leading` 和 `:baseline` 的 EDN map。`:baseline` 表示从行框顶部到
alphabetic 基线的距离；空字符串宽度为零，仍保留对应字体的行度量。

```cirru.no-check
measure-text! $ {} (:text "|Text layout / 文本排版") (:size 24) (:font-family |monospace) (:weight 700) (:style :italic) (:baseline :middle)
```

Run `./build.sh` followed by `calcit ./calcit.cirru` to run the maintained
Calcit demo. It prints the measurement map before opening the canvas, then
displays bold italic/top, regular/middle, and light/bottom text samples.

执行 `./build.sh` 后运行 `calcit ./calcit.cirru` 即可启动维护中的 Calcit demo。
它会在打开画布前打印测量 map，并显示粗斜体/top、常规/middle、细体/bottom 三组文本。

#### Paragraph layout and international text / 段落布局与国际化文本

Use `:paragraph` (or the `:text-block` alias) for wrapping and multi-line text.
It uses Skia Paragraph/TextLayout with ICU/BiDi shaping; it never slices UTF-8
bytes as a fallback. The existing single-line `:text` shape and
`measure-text!` API remain unchanged.

使用 `:paragraph`（或别名 `:text-block`）绘制自动换行和多行文本。实现直接使用带
ICU/BiDi shaping 的 Skia Paragraph/TextLayout，不会通过切分 UTF-8 字节来降级处理。
现有单行 `:text` shape 与 `measure-text!` API 保持不变。

```cirru.no-check
{} (:type :paragraph) (:text "|Calcit Paint paragraph\n中文段落 · explicit newline")
  :position $ [] 40 610
  :max-width 300
  :color $ [] 42 90 92
  :size 20
  :line-height 28
  :align :left
  :direction :ltr
  :max-lines 2
  :ellipsis "|…"
```

`position` is the top-left corner of the paragraph layout box. `:max-width`
and `:size` must be finite positive numbers. `:line-height`, when present, is
an absolute logical-pixel height and must also be positive. `:align` accepts
`:left`, `:center`, or `:right` and defaults to `:left`; `:direction` accepts
`:ltr` or `:rtl` and defaults to `:ltr`. `:max-lines` must be a positive
integer. A string `:ellipsis` requires `:max-lines`, which prevents a silently
ineffective truncation option. Font family, weight, style, and color behave the
same as on single-line text.

`position` 表示段落布局框的左上角。`:max-width` 与 `:size` 必须是有限正数；可选的
`:line-height` 是以逻辑像素表示的绝对行高，也必须为正数。`:align` 支持 `:left`、
`:center`、`:right`，默认 `:left`；`:direction` 支持 `:ltr`、`:rtl`，默认 `:ltr`。
`:max-lines` 必须为正整数；字符串 `:ellipsis` 必须与 `:max-lines` 一起使用，避免配置
省略号却不生效。字体族、字重、样式和颜色沿用单行文本语义。

`measure-paragraph!` accepts the layout fields above (drawing-only
`:position`, `:color`, and `:type` are unnecessary) and returns a homogeneous
`Map<Tag, Number>` containing `:width`, `:height`, `:line-count`, `:max-width`,
`:min-intrinsic-width`, `:max-intrinsic-width`, `:alphabetic-baseline`, and
`:ideographic-baseline`. Drawing and measurement use the same layout helper.

`measure-paragraph!` 接收上述布局字段（不需要仅绘制使用的 `:position`、`:color`、
`:type`），返回同构的 `Map<Tag, Number>`，字段包括 `:width`、`:height`、
`:line-count`、`:max-width`、`:min-intrinsic-width`、`:max-intrinsic-width`、
`:alphabetic-baseline` 与 `:ideographic-baseline`。绘制与测量共用同一布局实现。

The retained `calcit-paint.main` API gallery prints paragraph metrics and renders three
real paragraph shapes: Chinese/English with an explicit newline, constrained
two-line ellipsis, and right-to-left Arabic. Run it with the commands at the
top of this README.

保留的 `calcit-paint.main` API gallery 会打印段落度量，并实际绘制三组 paragraph shape：含显式
换行的中英文、受限为两行并带省略号的段落，以及从右向左的阿拉伯文。使用 README
开头的命令即可运行。

- Paint operations, with `ops`

```rust
PaintOps {
  position: Vec2,
  path: Vec<PaintPathTo>,
  line_style: Option<StrokeStyle>,
  fill_style: Option<PaintSource>,
},
```

Paths use Skia's path builder with this compact operation subset:

```cirru
[]
  [] :move-to $ [] 1 2
  [] :line-to $ [] 3 4
  [] :quadratic-bezier-to ([] 5 6) ([] 7 8)
  [] :cubic-bezier-to ([] 1 2) ([] 3 4) ([] 5 6)
  [] :close-path
```

The shorter aliases are also supported:
`bezier2-to` -> `quadratic-bezier-to`, and
`bezier3-to` -> `cubic-bezier-to`.

- Polyline, using `polyline`

```rust
Polyline {
  position: Vec2,
  stops: Vec<Vec2>,
  skip_first: bool,
  line_style: StrokeStyle,
},
```

- Image presentation / 图片展示，使用 `image` 与 Skia `Rect`

```rust
Image {
  file_path: String,
  x: f32, y: f32, w: f32, h: f32,
  crop: Option<Rect>, // Calcit map fields: :x, :y, :w, :h
  fit: ImageFit,
  sampling: ImageSampling,
}
```

The destination `:x` and `:y` must be finite; `:w` and `:h` must be finite and
positive. `:fit` is an optional tag:

| `:fit` | English | 中文 |
| --- | --- | --- |
| `:fill` (default) | Stretch to the destination rectangle; preserves the legacy behavior. | 拉伸到目标矩形；保持旧版本行为。 |
| `:contain` | Preserve aspect ratio and center the complete image inside the destination. | 保持宽高比，在目标矩形内居中显示完整图片。 |
| `:cover` | Preserve aspect ratio, fill the destination, and crop the source from the center. | 保持宽高比并填满目标矩形，从源图中心裁切。 |

`:sampling` is also optional. `:nearest` is the compatibility-preserving
default, `:linear` uses linear filtering, and `:cubic` uses Skia's Mitchell
cubic resampler. / `:sampling` 同样可省略；兼容默认值为 `:nearest`，
`:linear` 使用线性过滤，`:cubic` 使用 Skia 的 Mitchell 三次重采样。

`:crop` may be omitted or set to `nil`. When present it must be a map with
finite non-negative `:x` / `:y` and finite positive `:w` / `:h`. Scene
validation checks this structure without doing file I/O; after decoding, the
renderer also verifies that the crop stays inside the actual image and reports
the structural shape path on failure. / `:crop` 可以省略或设为 `nil`；存在时
必须是 map，其中 `:x` / `:y` 为有限非负数，`:w` / `:h` 为有限正数。
场景校验不读取文件，解码后渲染器会继续检查裁切范围是否位于真实图片内，
错误信息会包含结构化 shape 路径。

Decoded images use an LRU cache capped at 64 entries and 64 MiB of estimated
RGBA memory (`width * height * 4`). File-size or modification-time changes
invalidate an entry; an oversized image is still rendered but is not cached.
Missing files keep the legacy log-and-skip behavior. / 解码图片使用 LRU 缓存，
上限为 64 项及 64 MiB 预估 RGBA 内存（`width * height * 4`）。文件大小或
修改时间变化会使缓存失效；超限单图仍可渲染，但不会进入缓存。文件缺失时
保持原有的记录错误并跳过渲染行为。

The runnable `calcit-paint.main/render!` demo exercises legacy fill/nearest,
contain/linear, and cropped cover/cubic in one scene. / 可运行的
`calcit-paint.main/render!` demo 在同一场景中覆盖旧版 fill/nearest、
contain/linear，以及带 crop 的 cover/cubic。

Relative `:file-path` values resolve against the process working directory by
default. Call `set-resource-root!` once at startup to resolve them against a
project directory instead, so a bundled application keeps working regardless of
its launch directory. Absolute paths are always used unchanged, and an empty
string restores the default working-directory behavior.

相对 `:file-path` 默认相对进程工作目录解析。启动时调用一次 `set-resource-root!` 可改为相对
指定项目目录解析，使随包应用不受启动目录影响。绝对路径始终原样使用，空字符串恢复默认的
工作目录行为。

```cirru.no-check
set-resource-root! /path/to/project
```

`check-resources!` performs filesystem existence checks for `:image :file-path`
and single-line `:text :font-file`, after resource-root resolution. It returns
the same structured `PaintSceneDiagnostic` records as
`validate-scene-structured`, with code `:missing-resource`, the structural
scene `:path`, the offending `:field`, and the resolved filesystem `:actual`.
Unlike `validate-scene-structured`, this
call reads the filesystem, so it belongs in explicit validation or tooling
rather than every frame.

`check-resources!` 会在 resource-root 解析后，对 `:image :file-path` 与单行
`:text :font-file` 做文件存在性检查，返回与 `validate-scene-structured` 相同的结构化
`PaintSceneDiagnostic`：code 为 `:missing-resource`，包含 scene 结构路径 `:path`、
出错的 `:field` 与解析后的文件路径 `:actual`。
与 `validate-scene-structured` 不同，它会访问文件系统，因此应放在显式校验或工具流程中，
而不是每帧调用。



- Cached group, using `cached-group` (alias: `static-group`)

```rust
CachedGroup {
  cache_key: String,
  revision: i32,
  position: Vec2,
  width: i32,
  height: i32,
  children: Vec<Shape>,
}
```

- Hierarchical clips / 层级裁剪

`clip-rect` clips all descendants to rectangular bounds. `clip-rounded-rect`
(alias: `clip-rounded-rectangle`) uses the same `:radius` or independent
`:radius-x` / `:radius-y` fields as `rounded-rect`. Width, height, and radii
must be finite non-negative numbers. Radii larger than half the corresponding
dimension are clamped consistently by Skia painting and Paint hit testing; a
zero width or height produces an empty visual and interactive clip.

`clip-rect` 将所有后代裁剪到矩形边界；`clip-rounded-rect`（别名
`clip-rounded-rectangle`）使用与 `rounded-rect` 相同的 `:radius`，或分别使用
`:radius-x` / `:radius-y`。宽、高和半径必须是有限非负数；超过对应尺寸一半的半径会
在 Skia 绘制与 Paint 命中测试中一致地收窄；宽或高为零时，视觉与交互 clip 均为空。

```cirru.no-check
{} (:type :clip-rounded-rect) (:radius 20)
  :position $ [] 220 80
  :width 260
  :height 160
  :children $ [] $ {} (:type :translate) (:x 30) (:y 0)
    :children $ [] $ {} (:type :touch-area) (:dx 65) (:dy 18) (:cursor :pointer)
      :position $ [] 415 210
      :action :clipped-target
```

Clips are hierarchical intersections and retain the transform active at each
clip node. The same nested clip stack constrains Skia painting, hover/cursor
selection, pointer down, and pointer-triggered focus. This prevents invisible
content outside a scroll panel or rounded card from remaining interactive.
Singular clip transforms reject hits safely. Keyboard/programmatic focus remains
available because clipping affects pointer hit testing, not logical tab order.

裁剪按层级取交集，并保留每个 clip 节点处生效的 transform。同一组嵌套 clip stack
同时约束 Skia 绘制、hover/cursor、pointer down 与指针触发的 focus，避免滚动面板或
圆角卡片之外的不可见内容仍可交互。退化且不可逆的 clip transform 会安全地拒绝命中。
键盘与程序化 focus 仍然可用，因为裁剪只影响指针命中，不改变逻辑 tab 顺序。

- Opacity, using `opacity`, composites all children as one layer. `alpha` must
  be between `0` and `1`:

```cirru
{} (:type :opacity) (:alpha 0.6)
  :children $ [] $ {} (:type :circle)
    :position $ [] 80 80
    :radius 40
    :fill-color $ [] 20 80 60
```

- Touch Area, using `touch-area`

For handling events:

```rust
TouchArea {
  target: EventTarget {
    action: Option<Calcit>,
    path: Option<Calcit>,
    data: Option<Calcit>,
  },
  position: Vec2,
  children: Vec<Shape>,
  area: TouchAreaShape,
  cursor: Option<CursorIcon>,
  line_style: Option<StrokeStyle>,
  fill_style: Option<PaintSource>,
},
```

- Key listener, using `key-listener`

```rust
KeyListener {
  key: String,
  modifiers: Option<ShortcutModifiers>,
  focus_id: Option<String>,
  target: EventTarget {
    action: Option<Calcit>,
    path: Option<Calcit>,
    data: Option<Calcit>,
  },
  // children: Vec<Shape>, // TODO
},
```

- Focus area, using `focus-area` (alias: `focusable`)

```rust
FocusArea {
  id: String,
  target: EventTarget,
  position: Vec2,
  children: Vec<Shape>,
  area: TouchAreaShape,
  tab_index: i32,
  text_input: bool,
  line_style: Option<StrokeStyle>,
  fill_style: Option<PaintSource>,
}
```

`:action`, `:path`, and `:data` are optional on touch-area, key-listener, and
focus-area shape maps. Omitting a
field and passing an explicit `nil` are equivalent. Internally Paint stores
them as `Option<Edn>`; when a touch area or key listener matches, the emitted
event still contains all three legacy keys and uses `nil` for absent values.
This keeps existing event consumers compatible while allowing new Calcit demos
to omit meaningless placeholders.

`:action`、`:path` 与 `:data` 在 touch-area、key-listener、focus-area 三类 shape map
中均为可选字段；省略字段与显式传入
`nil` 等价。Paint 内部使用 `Option<Edn>` 存储；当 touch area 或 key listener
命中时，发出的事件仍保留这三个历史字段，缺失值以 `nil` 表示。因此旧事件消费代码
保持兼容，而新的 Calcit demo 不再需要填写无意义的占位值。

`touch-area` also accepts optional `:cursor` as a strict tag. Missing or `nil`
uses the platform default; strings and unknown tags are rejected by scene
validation. Paint accepts the W3C cursor names supported by winit, including
`:default`, `:pointer`, `:text`, `:crosshair`, `:grab`, `:grabbing`, `:move`,
`:not-allowed`, the directional resize tags, `:col-resize`, `:row-resize`,
`:all-scroll`, `:zoom-in`, and `:zoom-out`.

`touch-area` 还可使用严格 tag 类型的可选 `:cursor`。省略或传入 `nil` 时使用平台
默认光标；字符串和未知 tag 会被 scene validation 拒绝。Paint 接受 winit 支持的
W3C cursor 名称，包括 `:default`、`:pointer`、`:text`、`:crosshair`、`:grab`、
`:grabbing`、`:move`、`:not-allowed`、各方向 resize tag、`:col-resize`、
`:row-resize`、`:all-scroll`、`:zoom-in` 与 `:zoom-out`。

```cirru.no-check
{} (:type :touch-area) (:dx 80) (:dy 30) (:cursor :grab)
  :position $ [] 200 120
  :action :drag-card
  :path $ [] :card |demo
```

#### Interactive scene containers / 交互场景容器

`touch-area` and `focus-area` (including the `focusable` alias) accept an
optional `:children` list. Paint draws and registers the container first, then
draws its children in the same transform, clip, opacity, and compositing
context. A visual-only child therefore keeps the outer container's target;
nested interactive children are registered later and win overlapping pointer
and focus hit tests, matching their visual stacking order. `cached-group`
continues to reject an interactive container anywhere in its subtree.

`touch-area` 与 `focus-area`（包括 `focusable` 别名）支持可选的 `:children`
列表。Paint 会先绘制并注册容器，再在相同的 transform、clip、opacity 与合成效果
上下文中绘制其 children。因此纯视觉 child 保持外层容器的 target；嵌套交互 child
由于后注册，会在重叠的 pointer 与 focus 命中中胜出，与视觉堆叠顺序一致。
`cached-group` 仍拒绝其任何后代中的交互容器。

Children use the surrounding scene coordinate system: an interactive
container's `:position` defines its hit geometry but does not translate its
children. The retained API gallery includes a nested touch button and a
focusable container with an icon and label.

children 使用周围场景坐标系：交互容器的 `:position` 只定义自身 hit geometry，
不会平移 children。保留的 API gallery 包含嵌套 touch 按钮，以及带图标和标签的可聚焦
容器。

```cirru.no-check
{} (:type :touch-area) (:dx 120) (:dy 28)
  :position $ [] 240 160
  :action :outer
  :fill-color $ [] 210 70 48
  :children $ []
    {} (:type :text) (:text "|Outer container")
      :position $ [] 180 160
      :color $ [] 0 0 98
      :align :center
    {} (:type :touch-area) (:dx 34) (:dy 18)
      :position $ [] 320 160
      :action :inner
      :fill-color $ [] 285 76 54
      :children $ [] $ {} (:type :text) (:text |Inner)
        :position $ [] 320 160
        :color $ [] 0 0 98
        :align :center
```


#### Opt-in scene builders / 可选场景构造辅助

`calcit-paint.ui` provides opt-in builders for common controls. Each builder is
a pure Calcit function returning the same public scene map you would write by
hand, so the result still flows through `validate-scene`, `render-canvas!`, and
`render-to-png!` unchanged. Builders keep `:action`/`:path`/`:data`, focus, and
accessibility explicit and never hide them.

`calcit-paint.ui` 提供可选常用控件 builder。每个 builder 都是纯 Calcit 函数，返回与手写一致
的公开 scene map，因此结果仍可直接用于 `validate-scene`、`render-canvas!` 与
`render-to-png!`。builder 保持 `:action`/`:path`/`:data`、focus 与无障碍语义显式，不会隐藏它们。

| Builder / 构造辅助 | Output / 输出 |
| --- | --- |
| `button` + `ButtonOptions` | Accessible touch-area button with a centered label. / 带居中标签的可访问 touch-area 按钮。 |
| `touch-container` + `TouchContainerOptions` | Labelled touch-area container with configurable `:role`, stroke, and children. / 带标签的 touch-area 容器，可配置 `:role`、描边与 children。 |
| `text-input-focus-area` + `TextInputOptions` | `:text-input?` focus area with a focusable `:text-input` semantic node and value. / `:text-input?` focus area，带可聚焦 `:text-input` 语义节点与 value。 |
| `icon-label` + `IconLabelOptions` | Visual-only icon + label group with no interaction or accessibility semantics. / 纯视觉 icon + label group，无交互或无障碍语义。 |
| `demo-scene` | Composition of all builders into one validated scene. / 将所有 builder 组合为一个可校验场景。 |

Use builders for consistent, accessible geometry and defaults on common
controls; use a raw scene map when you need full control or a shape the helpers
do not cover. Optional target fields stay `Option<Dynamic>` in the options
struct and may be omitted; a present optional struct field is passed as
`(Option :some value)`.

需要一致、可访问的常用控件时使用 builder；需要完全控制或 helper 未覆盖的图元时直接写 scene
map。可选 target 字段在选项 struct 中是 `Option<Dynamic>`，可省略；需要传值时写成 `(Option :some value)`。

```cirru.no-check
ns app.ui $ :require
  calcit-paint.ui :refer $ button ButtonOptions touch-container TouchContainerOptions icon-label IconLabelOptions
  calcit-paint.core :refer $ validate-scene

let
    card-icon $ icon-label $ IconLabelOptions :label |Asset :x 70 :y 190 :gap (Option :some 34)
    scene $ {} (:type :group)
      :children $ []
        button $ ButtonOptions :id |save :label |Save :x 120 :y 70 :dx 120 :dy 40 :action $ Option :some :save
        touch-container $ TouchContainerOptions :id |card :label |Card :role :button :x 120 :y 150 :dx 200 :dy 60 :children $ Option :some ([] card-icon)
  assert= ([]) (validate-scene scene)
```

`calcit query examples calcit-paint.ui/button` (and the other four builders)
shows a minimal runnable validation example. `./scripts/check-cookbook.sh`
executes `demo-scene` end to end.

`calcit query examples calcit-paint.ui/button`（以及其余四个 builder）展示最小可运行校验示例。
`./scripts/check-cookbook.sh` 会端到端执行 `demo-scene`。

### Offscreen rendering and snapshots / 离屏渲染与快照

`render-to-png!` renders the same shape maps through a CPU raster surface and
writes one PNG to the explicit `:path`. Nothing is written unless this function
is called. The destination parent must already exist, and an existing file at
that exact path is replaced. `:scene` is required (`:shape` is an alias), while
`:background` defaults to transparent.

`render-to-png!` 使用同一套 shape map 和 CPU raster surface 绘制，并只向显式
`:path` 写入一个 PNG；没有调用该函数就不会写文件。目标父目录必须已经存在，指定路径
上的旧文件会被替换。必须提供 `:scene`（`:shape` 是兼容别名），`:background` 默认透明。

```cirru.no-check
render-to-png! $ {} (:path |snapshot.png) (:width 320) (:height 180)
  :background $ [] 225 25 12
  :scene $ {} (:type :group)
    :children $ [] $ {} (:type :rectangle)
      :position $ [] 20 20
      :width 120
      :height 80
      :fill-color $ [] 205 70 42
```

Width and height are integer logical pixels from `1` through `4096`, with a
total limit of `16,777,216` pixels. One logical pixel maps to one raster pixel.
The surface contract is CPU-backed RGBA8888, premultiplied alpha, and sRGB;
the window GPU surface is not part of the snapshot contract. Offscreen drawing
does not register touch, key, or focus targets. Geometry-only scenes are stable
enough for exact RGBA key-pixel and full pixel-hash assertions. PNG encoder
bytes, system font fallback, text shaping, and decoded external images may vary
across Skia/platform versions, so CI snapshots keep those out of cross-platform
exact hashes or maintain platform-specific baselines.

宽高必须是 `1` 到 `4096` 的整数逻辑像素，总像素数不超过 `16,777,216`；一个逻辑
像素对应一个 raster 像素。快照契约固定为 CPU-backed RGBA8888、预乘 alpha 与 sRGB，
不包含窗口 GPU surface。离屏绘制不会注册 touch、key 或 focus target。纯几何 scene
可以断言精确关键 RGBA 像素和完整 pixel hash；PNG encoder bytes、系统字体 fallback、
文字 shaping 及外部图片解码可能随 Skia/平台版本变化，因此跨平台 CI 的精确 hash 应避开
这些内容，或使用分平台 baseline。

`cached-group` is an optional CPU-raster prototype for static children. Its
children use local coordinates and the resulting image is placed at
`:position`. A cache hit requires the same `:cache-key`, `:revision`, `:width`,
and `:height`; callers must increment `:revision` whenever children or dependent
resources change. The process-wide LRU is bounded to 32 entries and 32 MiB
(`width × height × 4` bytes per entry). Interactive descendants are rejected
instead of silently losing events. This explicit invalidation model avoids
walking and hashing arbitrary heterogeneous EDN on every frame.

`cached-group` 是面向静态 children 的可选 CPU raster 原型；children 使用局部坐标，
缓存图片再放置到 `:position`。只有 `:cache-key`、`:revision`、`:width`、`:height`
全部相同才会命中；children 或依赖资源变化时，调用方必须递增 `:revision`。进程级 LRU
上限为 32 个 entry、32 MiB（每项占 `width × height × 4` 字节）。交互子节点会直接报错，
不会静默丢失事件。显式 revision 避免每帧遍历并 hash 任意异构 EDN。

The retained API gallery shows a cached badge. Press Shift+P there to explicitly run
`export-offscreen-demo!` and create `offscreen-demo.png` in the current working
directory; startup itself does not write the file.

保留的 API gallery 会显示 cached badge；在该场景按 Shift+P 会显式调用 `export-offscreen-demo!`，在当前
工作目录生成 `offscreen-demo.png`，程序启动本身不会写出该文件。

### Scene validation and diagnostics / 场景校验与诊断

`validate-scene` runs the same strict shape decoder used by windowed and
offscreen rendering. It returns `List<String>`: an empty list means the scene is
valid; every invalid sibling contributes one stable, structural-path diagnostic
such as `$.children[1].children[0]: expected a map, got true`. `nil` remains the
compatible empty scene. Valid scenes keep their existing rendering behavior.

`validate-scene` 使用窗口渲染与离屏渲染共用的严格 shape decoder，返回
`List<String>`：空列表表示 scene 合法；同级非法节点会分别产生稳定、可定位的结构路径
诊断，例如 `$.children[1].children[0]: expected a map, got true`。`nil` 继续作为兼容的
空 scene，合法 scene 的既有渲染行为不变。

For automation, `validate-scene-structured` returns
`List<PaintSceneDiagnostic>`. Every record contains `:path`, stable `:code`,
optional `:field`, `:expected`, `:actual`, and the user-facing `:message`.
`:path` and `:code` are public automation contracts; message wording may become
clearer in compatible releases. The function only validates and never mutates
the scene. `validate-scene` remains the compatible string API and is derived
from the same diagnostic records.

面向自动化时，`validate-scene-structured` 返回
`List<PaintSceneDiagnostic>`。每条记录包含 `:path`、稳定的 `:code`、可选的
`:field`、`:expected`、`:actual` 和面向用户的 `:message`。`:path` 与 `:code` 是公开
自动化契约；message 文案可在兼容版本中继续变得更清楚。该函数只校验而不修改 scene。
`validate-scene` 继续作为兼容字符串 API，并由同一组诊断记录产生。

| Code / 代码 | Meaning / 含义 | Typical repair / 常见修复 |
| --- | --- | --- |
| `:expected-map` | A scene node is not a map or compatible `nil` / scene node 不是 map 或兼容 `nil` | Replace the value with a shape map / 改为 shape map |
| `:missing-type`, `:invalid-type`, `:unknown-shape` | Missing, mistyped, or unsupported `:type` / `:type` 缺失、类型错误或不受支持 | Use a documented shape tag / 使用文档中的 shape tag |
| `:invalid-children` | `:children` is not a list / `:children` 不是 list | Wrap child nodes in `[]` / 用 `[]` 包住 child node |
| `:missing-field`, `:invalid-field` | A required field is missing or malformed / 必填字段缺失或格式错误 | Use `:field`, `:expected`, and `:actual` to repair it / 根据三者修复 |
| `:unsupported-value` | A tag/value is outside the closed set / tag/value 不在封闭集合中 | Select a documented value / 选择文档支持的值 |
| `:conflicting-fields` | Modern and legacy forms conflict / 新旧字段形式冲突 | Keep one field form / 只保留一种字段形式 |
| `:cached-group-interactive` | A cached subtree contains interactive nodes / 缓存子树包含交互节点 | Move touch/key/focus nodes outside `cached-group` / 将交互节点移出缓存组 |
| `:invalid-scene` | Stable fallback for another decoder failure / 其他 decoder 错误的稳定兜底 | Read `:message`, then reduce to the smallest invalid node / 根据 message 缩小非法节点 |

Agent/developer troubleshooting starts from the structured fields instead of
parsing prose:

| Symptom / 现象 | Inspect / 检查 | Repair / 修复 |
| --- | --- | --- |
| Wrong scalar/list/map type / 标量或容器类型错误 | `:path`, `:field`, `:expected`, `:actual` | Replace only the located field / 只替换定位到的字段 |
| Non-finite, negative, or zero geometry / 非有限、负数或零几何 | `:code :invalid-field` and geometry field | Use the documented finite range / 使用文档规定的有限范围 |
| Image resource does not render / 图片资源未绘制 | `file-path`, crop/fit/sampling diagnostic fields, then stderr for filesystem/decode failure | Use a local path and valid dimensions/options / 使用本地路径与合法尺寸/选项 |
| Legacy fill/stroke form conflicts / 旧 fill/stroke 形式冲突 | `:code :conflicting-fields` | Keep structured `:fill`/`:stroke` or the legacy fields, not both / 新旧形式二选一 |
| Cached interaction is rejected / 缓存交互被拒绝 | `:code :cached-group-interactive` | Cache visual children only / 只缓存视觉 child |

```cirru.no-check
let
    scene $ {} (:type :group)
      :children $ [] $ {} (:type :rounded-rect) (:width 160) (:height 70) (:radius 12)
    diagnostics $ validate-scene scene
  println diagnostics
```

Invalid nested shapes are no longer replaced with empty groups. Windowed
rendering reports the strict failure on stderr, while `render-to-png!` returns
the same diagnostic and does not write a partial PNG. Renderer diagnostics and
unknown drawing operations never print to stdout. The retained API gallery runs
`validate-scene-demo!` before opening the window and prints both a passing scene
and two expected nested failures, so the API is exercised by the normal demo.

非法嵌套 shape 不再被静默替换为空 group。窗口渲染会将严格校验失败写到 stderr；
`render-to-png!` 返回相同诊断，且不会写出不完整 PNG。渲染诊断与未知绘制操作均不再
污染 stdout。保留的 API gallery 会在打开窗口前实际运行 `validate-scene-demo!`，打印一个
通过的 scene 和两个预期的嵌套错误，因此正常 demo 会真实覆盖该 API。

### On-demand frames and animation timing / 按需帧与动画时钟

`request-frame!` schedules one `:frame` callback on the active Paint window. It
is intentionally one-shot: repeated requests before delivery are coalesced, and
continuous animation must request its next frame from the callback. Paint does
not switch the event loop to permanent polling, so an idle scene remains idle.
Calling it without an active blocking `launch-canvas!` callback returns an
error.

`request-frame!` 会在当前 Paint 窗口上调度一次 `:frame` callback。它是有意设计的
one-shot API：事件送达前的重复请求会合并；连续动画必须在 callback 内显式请求下一帧。
Paint 不会把事件循环切换成永久轮询，因此静止场景不会持续占用资源。没有活跃的
blocking `launch-canvas!` callback 时调用会返回错误。

```cirru.no-check
launch-canvas-typed! options $ fn (event)
  match event
    (:frame payload)
      do
        render-animation! $ :timestamp-ms payload
        request-frame!
    _ $ &unit
```

A frame event contains `:frame`, monotonic `:timestamp-ms`, `:delta-ms`, logical
`:width` and `:height`, and `:scale-factor`. The first delivered frame and the
first frame after an occluded, minimized, or suspended interval use a zero
delta. While paused, Paint retains at most one pending request and delivers it
after restoration; closing the window cancels it.

帧事件包含 `:frame` 序号、单调递增的 `:timestamp-ms`、`:delta-ms`、逻辑像素
`:width`/`:height` 与 `:scale-factor`。首帧以及窗口从遮挡、最小化或 suspended
状态恢复后的第一帧，其 delta 为零。暂停期间至多保留一个待处理请求，并在恢复后送达；
窗口关闭时请求会被取消。

The bundled runnable demo requests one startup frame and then stays idle. Press
`A` to start or pause its animated circle, demonstrating explicit frame
chaining without a busy loop.

随仓库提供的可运行 demo 会在启动时请求一帧，随后保持空闲。按 `A` 可开始或暂停圆形
动画，用于演示不依赖 busy loop 的显式逐帧调度。

### Window lifecycle / 窗口生命周期

`launch-canvas!` remains compatible: it opens one resizable 1100×760 logical-pixel
window titled `Calcit Paint`, without an explicit minimum size. New applications
can pass the nominal `WindowOptions` value to `launch-canvas-typed!`; the
compatible `launch-canvas-with-options!` entry remains available for map-based
callbacks.
Every field is required and checked at the native boundary: dimensions must be
finite and positive, minimum dimensions cannot exceed the initial dimensions,
and maps or unrelated structs are rejected. Paint intentionally remains a
single-window module; a second launch fails explicitly.

`launch-canvas!` 保持兼容：它仍打开一个标题为 `Calcit Paint`、逻辑尺寸为
1100×760、可调整大小且没有显式最小尺寸的单窗口。新应用可以把 nominal
`WindowOptions` 传给 `launch-canvas-typed!`；兼容入口
`launch-canvas-with-options!` 继续提供 map callback。所有字段都必须提供，并会在
native 边界严格校验：尺寸必须是有限正数，最小尺寸不得超过初始尺寸，map 或其他
struct 会被拒绝。Paint 仍有意保持单窗口模型，重复启动会明确报错。

```cirru.no-check
launch-canvas-typed!
  WindowOptions (:title "|My Paint window") (:width 1100) (:height 760) (:min-width 720) (:min-height 520) (:resizable? true)
  fn (event)
    match event
      (:key-down payload)
        match (:name payload)
          |T $ set-window-title! "|Updated title"
          |S $ request-window-size! 980 700
          |Q $ close-window!
          _ $ println payload
      _ $ println event
```

Runtime requests are valid only while a launch callback is active. They enter a
FIFO queue and are applied on the event loop after the current callback returns,
so a request never re-enters that callback. A successful `Unit` return means
“queued”, not “accepted by the platform”. Title updates produce an applied
`:window-request` event. A size request produces either `:status :confirmed`
with logical `:actual-width`, `:actual-height`, and `:matched?`, or
`:status :pending` with those acknowledgement fields set to `nil`; a subsequent
`:resize` event is authoritative. `:matched? false` reports a clamped or denied
platform result. Resize events now also include `:scale-factor`, and display
scale changes emit `:type :scale-factor` with the current logical size.

运行期请求仅能在 launch callback 活跃期间调用。请求进入 FIFO 队列，并在当前
callback 返回后由 event loop 串行应用，因此不会重入 callback。成功返回 `Unit` 只表示
“已入队”，不表示平台已经接受。标题更新会产生 applied 的 `:window-request` 事件。
尺寸请求会产生两类确认：`:status :confirmed` 携带逻辑尺寸
`:actual-width`、`:actual-height` 和 `:matched?`；`:status :pending` 时这些确认字段为
`nil`，后续 `:resize` 才是权威结果。`:matched? false` 表示平台进行了限制或拒绝。
`:resize` 现在也包含 `:scale-factor`，显示缩放变化会发送包含当前逻辑尺寸的
`:type :scale-factor` 事件。

The typed callback maps these acknowledgements to distinct
`:window-title-applied` and `:window-size-request` variants, so application code
does not need to branch on a second `:operation` tag. The legacy callback shape
is unchanged.

强类型 callback 会把两类确认分别映射为 `:window-title-applied` 与
`:window-size-request` variant，应用不必再对第二层 `:operation` tag 分支；旧 callback
结构保持不变。

Closing emits exactly one `{:type :window-close :reason ...}` event before the
event loop returns. Reasons are `:requested`, `:system`, `:escape`,
`:render-error`, `:smoke`, or the defensive `:event-loop` fallback. The bundled
runnable demo uses configured startup options; press `T` to change its title,
`S` to request 980×700, and `Q` to close it safely.

关闭前会且仅会发送一次 `{:type :window-close :reason ...}` 事件，随后 event loop
返回。reason 可能为 `:requested`、`:system`、`:escape`、`:render-error`、`:smoke`
或兜底的 `:event-loop`。仓库内可运行 demo 已使用启动配置；按 `T` 修改标题，按 `S`
请求 980×700，按 `Q` 安全关闭。

### Nominal PaintEvent protocol / Nominal PaintEvent 协议

`launch-canvas-typed!` is the preferred entry for new Calcit applications. Its
callback receives the closed `PaintEvent` enum instead of legacy `nil` and
heterogeneous maps. Startup is `(:ready)`; every payload-bearing variant uses a
nominal struct, and `match` checks variant names, payload arity, and exhaustiveness.
The bundled runnable demo uses this entry and matches all 32 variants.

新 Calcit 应用优先使用 `launch-canvas-typed!`。callback 接收封闭的 `PaintEvent`
enum，不再接收旧版 `nil` 与异构 map。启动事件为 `(:ready)`；所有带 payload 的 variant
都使用 nominal struct，`match` 会检查 variant 名称、payload 数量与穷尽性。仓库内可运行
demo 已切换到该入口，并完整匹配全部 32 个 variant。

Payloads are grouped by domain: `PaintPointerEvent`, `PaintKeyboardEvent`,
`PaintFocusEvent`, `PaintTextInputEvent`, `PaintFileEvent`, `PaintFrameEvent`,
and the window payload structs. Optional protocol fields use `Option<T>` rather than `nil`.
Application-defined `:action`, `:path`, and `:data` are intentionally isolated
inside `PaintTarget` as `Option<Dynamic>`; this is the only open application
payload in the public event model.

Payload 按领域拆分为 `PaintPointerEvent`、`PaintKeyboardEvent`、`PaintFocusEvent`、
`PaintTextInputEvent`、`PaintFileEvent`、`PaintFrameEvent` 以及各类 window payload
struct。协议中的
可选字段使用 `Option<T>`，不再使用 `nil`。应用自定义的 `:action`、`:path`、`:data`
被集中隔离在 `PaintTarget` 中，以 `Option<Dynamic>` 表达；这是公开事件模型唯一开放的
应用 payload。

```cirru.no-check
launch-canvas-typed! options $ fn (event)
  match event
    (:ready) (request-frame!)
    (:frame frame)
      render-frame! $ :timestamp-ms frame
    (:mouse-down pointer)
      match $ :action $ :target pointer
        (:some action) (dispatch! action)
        (:none) &unit
    (:window-close close)
      println $ :reason close
    _ $ println event
```

The native transport first emits a private `PaintEventFfi<Map<Tag, Dynamic>>`
envelope. `paint-event-from-ffi` immediately and strictly decodes that map into
the public structs: missing required fields, wrong nested types, unknown fields,
unknown event variants, and unsupported window operations fail explicitly.
`launch-canvas!` and `launch-canvas-with-options!` remain source-compatible and
continue to deliver their original map protocol.

native transport 会先产生私有的 `PaintEventFfi<Map<Tag, Dynamic>>` envelope，随后
`paint-event-from-ffi` 立即严格解码为公开 struct：缺少必填字段、嵌套类型错误、未知
字段、未知 event variant 或不支持的 window operation 都会明确失败。
`launch-canvas!` 与 `launch-canvas-with-options!` 保持源码兼容，并继续发送原有 map
协议。

After `:ready`, Paint emits one `:window-theme` observation. Its nominal
`PaintWindowThemeEvent` payload contains `:theme` (`:light`, `:dark`, or
`:unknown`) and `:initial? true`. Later winit system-theme changes emit the same
variant with `:initial? false` and request redraw. The typed decoder rejects any
other theme tag; compatible callbacks receive the stable map form.

在 `:ready` 之后，Paint 会发送一次 `:window-theme` 观测事件。其 nominal
`PaintWindowThemeEvent` payload 包含 `:theme`（`:light`、`:dark` 或 `:unknown`）
以及 `:initial? true`。之后 winit 的系统主题变化会以相同 variant 发送
`:initial? false` 并请求重绘。强类型 decoder 会拒绝其他 theme tag；兼容 callback
继续接收稳定的 map 形式。

### Calcit type boundaries / Calcit 类型边界

Public wrappers use explicit `Unit` returns for side effects. Drawing and
offscreen-export payloads are generic because each operation accepts a
different EDN shape, while text and paragraph measurement return
`Map<Tag, Number>`. `build-art-scene` returns `Map<Tag, ArtSceneValue>`.
The recursive union covers tags, strings, numbers, booleans, lists, and nested
scene maps. The two compatible blocking launch APIs still deliver legacy
`nil` and heterogeneous event maps. Text and paragraph options and four UI
builders also use open maps.
`paint-event-from-ffi` preserves the input Map value type as a generic parameter until strict nominal decoding. The visual-only
`icon-label` returns `Map<Tag, IconSceneValue>` with a recursive union for
tags, text, numbers, lists, and nested scene maps. Callback result type `R` remains generic; all
three launch APIs discard that result inside an adapter and
return the serializable `:handled` tag to the blocking ABI because Calcit
`Unit` is intentionally not Cirru EDN. These reviewed boundaries retain their
real open types rather than being misrepresented as homogeneous values or JS
FFI. CI checks every project namespace with strict preprocessing and uses the
current weak-types dynamic-method view, without a retired quality baseline.
Text and paragraph measurement results are decoded at the native adapter
boundary as `Map<Tag, Number>`, not merely declared as that type.

Native blocking transport currently reconstructs anonymous Enums, even when the
Rust envelope carries a type name. The internal wire decoder checks `enum?`
at its entry and validates each variant payload.
The public `paint-event-from-ffi` signature stays nominal and delegates to the
same decoder, without duplicating the event branches. Unknown wire variants raise.
This boundary was verified with the real single-frame blocking canvas smoke,
not only the attached tests that construct nominal events directly.

公开 wrapper 的副作用返回值均显式声明为 `Unit`。不同绘制与离屏导出操作接收不同 EDN
shape，因此 payload 使用泛型；单行文字与段落测量结果均明确为 `Map<Tag, Number>`。
`build-art-scene` 返回 `Map<Tag, ArtSceneValue>`，递归 union 覆盖 Tag、字符串、
数值、布尔值、列表和嵌套场景 Map。两个兼容的 blocking launch API 先送达
`nil`，随后送达异构事件 Map。单行文字与段落选项、四个 UI builder 也使用开放 Map。
`paint-event-from-ffi` 在严格 nominal 解码前保留调用方传入的 Map 值类型。纯视觉
`icon-label` 返回 `Map<Tag, IconSceneValue>`，递归 union 覆盖 Tag、文本、
数值、列表和嵌套场景 Map。
callback 返回类型 `R` 仍为泛型；三个 launch API
都在内部 adapter 中丢弃该结果，
并向 blocking ABI 返回
可序列化的 `:handled` tag，因为 Calcit `Unit` 本身并不是 Cirru EDN。这些已审核边界
保留真实开放类型，不会被错误标成同构类型或 JS FFI。CI 严格检查全部项目命名空间，
并使用当前 weak-types dynamic-method 视图，不再保留已弃用的 quality baseline。
文本与段落测量返回值在 native adapter 边界解码为 `Map<Tag, Number>`，而不只是声明
这一返回类型。状态构造使用首选 `defref`，分支使用 `match`。

native blocking transport 当前收到的是匿名 Enum，即使 Rust envelope 带有类型名。
内部 wire decoder 在入口用 `enum?` 确认容器，并逐分支校验 payload。公开 `paint-event-from-ffi` 保留原 nominal 签名，
共享同一份原事件分支与 payload decoder；未知 wire variant 明确报错。
该边界已经由真实单帧 blocking canvas smoke 验证，而不只依赖直接构造 nominal
事件的附带测试。

### Input events / 输入事件

The compatible launch APIs continue to emit Calcit maps. Their existing
`:type`, `:x`, `:y`, `:dx`, `:dy`, `:action`, `:path`, and `:data` fields are
unchanged. `launch-canvas-typed!` exposes the same semantics through
`PaintEvent` and nominal payload structs. Legacy pointer events now add
`:modifiers`, a map containing `:shift?`, `:control?`, `:alt?`, and `:super?`.
`mouse-down` and `mouse-up` also include `:button`: `:primary`, `:secondary`,
`:middle`, `:back`, `:forward`, or `:other`; `:other` includes numeric
`:button-id`.

兼容 launch API 继续发送 Calcit map，既有的 `:type`、`:x`、`:y`、`:dx`、`:dy`、
`:action`、`:path`、`:data` 字段保持不变；`launch-canvas-typed!` 则通过
`PaintEvent` 与 nominal payload struct 暴露相同语义。旧版指针事件新增
`:modifiers` map，其中包括
`:shift?`、`:control?`、`:alt?`、`:super?`。`mouse-down` 与 `mouse-up` 还会提供
`:button`：`:primary`、`:secondary`、`:middle`、`:back`、`:forward` 或 `:other`；
`:other` 同时提供数字 `:button-id`。

Native desktop file ingress is exposed as `:file-hover`, `:file-drop`, and
`:file-hover-cancel`. Compatible callbacks receive maps; typed callbacks receive
`PaintFileEvent` or `PaintFileHoverCancelEvent`. Hover/drop payloads include a
nominal Calcit `FsPath`, the latest logical `:x` / `:y`, and `PaintModifiers`.
Cancellation deliberately has no fabricated path. Paint never reads, copies, or
uploads a dropped file: the application owns every follow-up filesystem effect.
Host paths that cannot be represented as UTF-8 are rejected with an explicit
stderr diagnostic instead of lossy conversion. The bundled demo is runnable with
the normal launch command—drag a file over the window and drop it to see the
typed lifecycle status update.

桌面原生文件输入以 `:file-hover`、`:file-drop`、`:file-hover-cancel` 暴露。兼容
callback 接收 map，强类型 callback 接收 `PaintFileEvent` 或
`PaintFileHoverCancelEvent`。hover/drop payload 包含 nominal Calcit `FsPath`、最近的
逻辑坐标 `:x` / `:y` 与 `PaintModifiers`；取消事件不会伪造 path。Paint 不会自动读取、
复制或上传被拖入的文件，后续文件系统副作用完全由应用决定。无法表示为 UTF-8 的宿主
路径会通过 stderr 明确拒绝，而不是有损转换。仓库内 demo 可用常规启动命令直接运行；
把文件拖过窗口并放下即可看到强类型生命周期状态变化。

### Native open/save dialogs / 原生打开与保存对话框

`open-file-dialog!` and `save-file-dialog!` queue one native dialog through
`PaintFileDialogOptions`; they return `Unit` immediately and never block the
Calcit callback or winit event loop. The closed `:file-dialog-result` event
echoes `:request-id`, reports `:operation` (`:open` or `:save`) and terminal
`:status` (`:selected`, `:cancelled`, or `:failed`), and carries an optional
nominal `FsPath` or explicit error. Filters use a label and extensions without
leading dots. Only one dialog can be pending for the active single window.
Linux desktop portal/X11 behavior varies by session; CI covers request/result
transport rather than attempting to automate a system dialog.

`open-file-dialog!` 与 `save-file-dialog!` 通过 `PaintFileDialogOptions` 排队请求一个
原生对话框，立即返回 `Unit`，不会阻塞 Calcit callback 或 winit event loop。封闭的
`:file-dialog-result` 事件会回传 `:request-id`，提供 `:operation`（`:open` 或 `:save`）
和终态 `:status`（`:selected`、`:cancelled` 或 `:failed`），并携带可选 nominal `FsPath`
或明确错误。过滤器由显示名称和不带前导点的扩展名构成。单窗口同时最多只能有一个待完成
的对话框。Linux portal/X11 行为会随 session 而异；CI 验证请求/结果传输，但不自动操作
系统对话框。

### Text clipboard / 文本剪贴板

`write-clipboard-text!` and `read-clipboard-text!` expose the platform's default
clipboard as a serialized UTF-8 text effect. The write API returns `Unit`; the
read API returns `String`. Initialization, empty/non-text content, occupied
clipboard state, and unsupported desktop environments fail explicitly through
the existing C-safe FFI error path. Image, HTML, file-list, primary-selection,
and background-change polling APIs are deliberately outside this boundary.

`write-clipboard-text!` 与 `read-clipboard-text!` 把平台默认剪贴板暴露为串行 UTF-8
文本副作用；写入返回 `Unit`，读取返回 `String`。初始化失败、空或非文本内容、剪贴板
被占用以及桌面环境不支持等情况，都会通过现有 C-safe FFI 错误路径明确失败。图片、HTML、
文件列表、primary selection 与后台变更轮询不在此边界内。

Paint keeps one lazily initialized clipboard handle so Linux X11/XWayland
selection ownership remains valid while the application runs and Windows access
is serialized. The handle is released when the winit event loop exits. Pure
Wayland data-control is not enabled because compositor support is not universal;
XWayland remains the Linux fallback. The bundled runnable demo uses `Shift+C` to
write bilingual sample text and `Shift+V` to read it back, displaying both states
inside the window.

Paint 保留一个惰性初始化的 clipboard handle，使 Linux X11/XWayland selection 在
应用运行期间保持 ownership，同时串行化 Windows 访问；winit event loop 退出时会释放
该 handle。由于 compositor 支持并不统一，本阶段不启用纯 Wayland data-control，Linux
仍以 XWayland 为兼容路径。仓库内可运行 demo 使用 `Shift+C` 写入双语样例文本，使用
`Shift+V` 读回，并在窗口中显示状态。

`:clicks` is counted separately for each button. A sequence continues when the
next press happens within 500 ms and within four logical pixels; otherwise it
restarts at `1`. `mouse-move` and `mouse-wheel` retain `:clicks` with the most
recent count rather than a hard-coded value.

`:clicks` 会为每个 button 单独计数：下一次按下发生在 500 ms 内且距离不超过四个
逻辑像素时，计数会递增；否则从 `1` 重新开始。`mouse-move` 与 `mouse-wheel`
保留 `:clicks`，其值为最近一次计数，而不再固定为常数。

Paint tracks the topmost, last-drawn `touch-area` under the pointer. Crossing
between targets emits `:pointer-leave` before `:pointer-enter`; both events carry
`:x`, `:y`, `:modifiers`, `:action`, `:path`, `:data`, `:cursor`, and
`:captured? false`. Stable scene paths preserve hover across redraws. If the
hovered target is removed, Paint emits its leave event and then enters the newly
revealed target at the same position. Leaving the window emits the compatible
`:mouse-leave` plus the target's `:pointer-leave`, and restores the default
system cursor.

Paint 跟踪指针下最后绘制、位于最上层的 `touch-area`。跨目标时先发送
`:pointer-leave`，再发送 `:pointer-enter`；两者均包含 `:x`、`:y`、`:modifiers`、
`:action`、`:path`、`:data`、`:cursor` 与 `:captured? false`。稳定 scene path 会让
hover 在重绘之间保持不变。若 hovered target 被移除，Paint 会先发送其 leave，再进入
同一位置新露出的目标。指针离开窗口时仍发送兼容的 `:mouse-leave`，同时发送目标的
`:pointer-leave`，并恢复默认系统光标。

Both topmost selection and hover reconciliation honor every ancestor
`clip-rect` / `clip-rounded-rect`. Changing a clip while the pointer is
stationary can therefore emit leave/enter on the next rendered scene. An
already established pointer capture continues routing to its target while that
target remains mounted; releasing capture immediately reconciles against the
new clip stack.

最上层目标选择与 hover reconcile 都会遵守所有祖先 `clip-rect` /
`clip-rounded-rect`。因此，即使指针静止，下一次 scene 渲染改变 clip 后也可能发送
leave/enter。已经建立的 pointer capture 在目标仍存在时继续路由；释放 capture 后会立刻
按新的 clip stack 重新计算 hover。

Pressing a mouse button inside a touch area establishes pointer capture for that
button. Captured `:mouse-move` and the matching `:mouse-up` continue to use the
original target outside its hit geometry and include `:captured? true`, the
button, and drag `:dx`/`:dy`. Release ends capture and immediately reconciles
hover. Target removal, window exit, or window-focus loss emits
`:pointer-cancel` with `:cancelled? true` and reason `:target-removed`,
`:window-leave`, or `:window-blur`. Capture is event-routing semantics; it does
not confine or lock the physical cursor.

在 touch area 内按下鼠标会为该 button 建立 pointer capture。即使移出命中几何，
被捕获的 `:mouse-move` 与对应 `:mouse-up` 仍路由给原目标，并包含
`:captured? true`、button 以及拖拽 `:dx`/`:dy`。释放后结束 capture 并立即重新计算
hover。目标移除、指针离开窗口或窗口失焦时会发送 `:pointer-cancel`，其中包含
`:cancelled? true`，reason 分别为 `:target-removed`、`:window-leave` 或
`:window-blur`。Capture 仅定义事件路由，不会限制或锁定物理光标。

The bundled runnable demo contains overlapping `:grab` and `:crosshair` areas,
plus a translated touch target partially hidden by a rounded clip. Move across
the visible clip edge, then test the invisible continuation outside it; hover
and the system cursor stop exactly at the painted boundary. Press and drag
outside a target to verify that capture still routes until release. The status
line shows all transitions, with updates coalesced through `request-frame!`.

随仓库提供的可运行 demo 包含重叠的 `:grab` / `:crosshair` 区域，以及部分隐藏在圆角
clip 内、经过 translate 的 touch target。沿可见裁剪边缘移动，再测试边缘外不可见的延伸
区域，hover 与系统光标会准确止于绘制边界；按下后拖出目标则仍会捕获到释放为止。状态行
展示全部转换，并通过合并的 `request-frame!` 更新。

Keyboard events include layout-aware `:name`, legacy numeric `:key-code`,
portable `:physical-key`, and `:modifiers`. `:name` is the logical key and can
vary with the active keyboard layout; single-character names retain the
uppercase behavior used by existing listeners. `:physical-key` is a winit
physical code name such as `"KeyD"`; for unknown hardware it is an
`"Unidentified(...)"` string containing a platform-native code. Keep
cross-platform shortcuts on `:name`; use `:physical-key` only when a physical
layout-independent binding is required. The legacy number is retained for
compatibility but should not be used as a portable identifier.

键盘事件包含布局相关的 `:name`、旧版数字 `:key-code`、可移植的 `:physical-key`
和 `:modifiers`。`:name` 是逻辑键名，会受当前键盘布局影响；单字符键名仍保持旧
listener 使用的大写行为。`:physical-key` 是 winit 的物理键名，例如 `"KeyD"`；
未知硬件会使用包含平台原生 code 的 `"Unidentified(...)"` 字符串。跨平台快捷键
优先使用 `:name`；只有需要与物理键位无关的绑定时才使用 `:physical-key`。旧版数字
字段为兼容保留，不应作为可移植标识。

#### Focus, shortcuts, and IME / 焦点、快捷键与 IME

A `:focus-area` uses the same circle (`:radius`) or centered rectangle (`:dx`
and `:dy`) geometry as `:touch-area`. It requires a stable string
`:focus-id`; optional `:tab-index` defaults to `0`, and negative values exclude
the area from Tab traversal. Equal indices retain render registration order.
`:text-input? true` enables the platform IME only while that area owns focus.
Duplicate focus IDs in one rendered scene are rejected.

`:focus-area` 使用与 `:touch-area` 相同的圆形（`:radius`）或中心矩形（`:dx`、
`:dy`）几何。它要求稳定的字符串 `:focus-id`；可选 `:tab-index` 默认为 `0`，负值
表示不参加 Tab 导航，相同 index 按渲染注册顺序排列。只有获得焦点且声明
`:text-input? true` 的区域会启用平台 IME。同一帧出现重复 focus ID 会直接报错。

```cirru.no-check
{} (:type :focus-area) (:focus-id |field-a) (:tab-index 0) (:text-input? true)
  :position $ [] 180 450
  :dx 140
  :dy 32
  :action :focus-demo
  :fill-color $ [] 215 70 45

{} (:type :key-listener) (:key |K) (:action :focus-first)
  :modifiers $ {} $ :shift? true

{} (:type :key-listener) (:key |Enter) (:focus-id |field-a) (:action :field-submit)
```

Primary-clicking an area transfers focus; clicking outside all focus areas
clears it. Tab and Shift+Tab traverse and wrap. Focus transitions emit
`:focus-in`/`:focus-out` with `:focus-id`, `:related-focus-id`, `:reason`, and
the target's existing `:action`/`:path`/`:data`. Reasons are `:pointer`,
`:tab`, `:programmatic`, `:escape`, `:window-blur`, or `:removed`. Removing a
focused node on the next rendered frame clears focus rather than leaving a
stale owner. Window blur clears focus; Escape first cancels composition and
clears focus, and retains the historical exit behavior only when no focus or
composition is active.

主键点击区域会转移焦点，点击所有 focus area 之外会清除焦点；Tab 与 Shift+Tab
循环导航。焦点变化发送 `:focus-in`/`:focus-out`，包含 `:focus-id`、
`:related-focus-id`、`:reason` 及目标原有的 `:action`/`:path`/`:data`。reason
可能为 `:pointer`、`:tab`、`:programmatic`、`:escape`、`:window-blur` 或
`:removed`。下一帧移除已聚焦节点会清除焦点，不会留下失效 owner；窗口失焦也会
清除焦点。Escape 会先取消 composition 并清焦点，仅在没有焦点和 composition 时保留
历史上的退出窗口行为。

Calcit can request and release focus with `focus!` and `blur!`, and query one
ID with `focused?`. `focus!` rejects an ID that is not registered in the
current rendered scene. Programmatic transition events are delivered after the
current callback returns, avoiding reentrant Calcit callbacks.

Calcit 可通过 `focus!`、`blur!` 请求或释放焦点，并用 `focused?` 查询指定 ID。
`focus!` 会拒绝当前已渲染 scene 中不存在的 ID。程序化焦点事件会在当前 callback
返回后投递，避免 Calcit callback 重入。

```cirru.no-check
focus! |field-a

focused? |field-a

blur!
```

#### Accessibility semantic tree / 可访问性语义树

Paint exposes accessibility only when an interactive `touch-area` or `focus-area`
has an explicit `:accessibility` map. This avoids guessing semantics from pixels
and keeps rendering and hit-testing unchanged. Each annotation requires a stable
string `:id`, a `:role` of `:button`, `:text-input`, or `:image`, and a nonempty
`:label`. Optional `:value` is a string, `:enabled?` defaults to `true`, and
`:focusable?` defaults to `false`. A focusable annotation must be attached to a
`focus-area`. A `:role :text-input` annotation may also declare
`:selection-start` and `:selection-end`: non-negative Unicode scalar indices
into `:value` forming a half-open `[start, end)` selection, where `start == end`
is a caret. They must appear together, require `:value`, and are rejected when
`start > end` or `end` exceeds the value's Unicode scalar length. Duplicate
accessibility IDs in one rendered frame are rejected.

Paint 仅在交互式 `touch-area` 或 `focus-area` 显式提供 `:accessibility` map 时暴露
可访问性语义；它不会从像素推断语义，因此不改变渲染或 hit-test。每个标注都要求稳定字符串
`:id`、`:button` / `:text-input` / `:image` 之一的 `:role`，以及非空 `:label`。
可选 `:value` 为字符串；`:enabled?` 默认 `true`，`:focusable?` 默认 `false`。可聚焦
标注必须挂在 `focus-area` 上。`:role :text-input` 标注还可声明 `:selection-start` 与
`:selection-end`：对 `:value` 的非负 Unicode scalar 索引，构成半开区间 `[start, end)`，
`start == end` 表示 caret。二者必须同时出现且依赖 `:value`；当 `start > end` 或 `end`
超过 value 的 Unicode scalar 长度时会被拒绝。同一渲染帧中重复的 accessibility ID 会被拒绝。

```cirru.no-check
{} (:type :touch-area) (:dx 80) (:dy 24)
  :position $ [] 280 180
  :action :save-document
  :fill-color $ [] 210 76 48
  :accessibility $ {} (:id |save-document) (:role :button) (:label "|Save document / 保存文档") (:enabled? true)

{} (:type :focus-area) (:focus-id |editor) (:text-input? true)
  :position $ [] 280 250
  :dx 180
  :dy 28
  :action :edit-document
  :accessibility $ {} (:id |editor) (:role :text-input) (:label "|Document body / 文档正文") (:value |Draft) (:focusable? true)
```

The AccessKit tree is rebuilt from the latest rendered scene after redraw, with
the transformed interactive bounds. Platform `Focus` and `Click` requests are
translated to typed `(:accessibility-action payload)` events. Enabled
`:text-input` annotations on `focus-area` additionally publish AccessKit
`SetValue`, `SetTextSelection`, and `ReplaceSelectedText`, backed by a `TextRun`
child that carries the value and Unicode scalar character lengths. They become
operations `:set-value` (`:value` as `Option<String>`), `:set-text-selection`,
and `:replace-selected-text`; selection operations carry optional
`:selection-start`/`:selection-end` (`Option<Number>`, Unicode scalar indices)
and replacement adds `:text` (`Option<String>`). Invalid ranges, wrong action
data, and disabled or non-text-input nodes are rejected natively before any event
is emitted. The native layer never changes application state: handle the event in
Calcit, then render the new `:accessibility :value` and selection on the next
frame. The retained API gallery does exactly this for Focus A.
`PaintAccessibilityActionEvent` contains `:id`, `:operation` (`:focus`,
`:activate`, `:set-value`, `:set-text-selection`, or `:replace-selected-text`),
optional `:value`, `:selection-start`, `:selection-end`, `:text`, and the
existing `PaintTarget`; focus also uses the same focus transition and IME
lifecycle as pointer/Tab focus. Disabled nodes publish no action.

AccessKit tree 会在每次重绘后根据最新 scene 与变换后的交互 bounds 重建。平台的
`Focus` 与 `Click` 请求会转换为强类型 `(:accessibility-action payload)` 事件；启用的
`focus-area` 上 `:text-input` 标注还会发布 AccessKit `SetValue`、`SetTextSelection` 与
`ReplaceSelectedText`，并由携带 value 与 Unicode scalar 字符长度的 `TextRun` 子节点支撑。
它们转换为 operation `:set-value`（`:value` 为 `Option<String>`）、`:set-text-selection`
与 `:replace-selected-text`；selection 操作携带可选 `:selection-start`/`:selection-end`
（`Option<Number>`，Unicode scalar 索引），替换额外带 `:text`（`Option<String>`）。非法
range、错误 action data、disabled 或非 text-input 节点会在 native 层被拒绝，不会发出事件。
native 层绝不直接修改应用状态：应由 Calcit 处理该事件，再在下一帧渲染新的
`:accessibility :value` 与 selection。保留的 API gallery 已对 Focus A 这样处理。
`PaintAccessibilityActionEvent` 包含 `:id`、`:operation`（`:focus`、`:activate`、
`:set-value`、`:set-text-selection` 或 `:replace-selected-text`）、可选 `:value`、
`:selection-start`、`:selection-end`、`:text` 及既有 `PaintTarget`。focus 同时复用
pointer/Tab 焦点的 transition 与 IME 生命周期；禁用节点不会发布任何 action。

An old `:key-listener` without `:modifiers` remains a wildcard over modifier
state. Supplying a `:modifiers` map makes all four flags (`:shift?`,
`:control?`, `:alt?`, `:super?`) an exact chord; omitted flags mean `false`.
Matched chord events add `:shortcut? true`. Optional `:focus-id` restricts a
listener to that current owner. This preserves legacy single-key listeners
while making shortcuts deterministic.

旧 `:key-listener` 不提供 `:modifiers` 时仍忽略 modifier 状态，保持兼容。显式提供
`:modifiers` map 后，`:shift?`、`:control?`、`:alt?`、`:super?` 四个 flag 会做
精确 chord 匹配，省略的 flag 表示 `false`；命中事件增加 `:shortcut? true`。可选
`:focus-id` 会把 listener 限定到当前焦点 owner。

For a focused text-input area, winit IME events map to `:ime-enabled`,
`:composition-start`, `:composition-update`, `:composition-end`,
`:text-input`, and `:ime-disabled`. Composition events carry `:text`,
`:cursor-start`, and `:cursor-end`; cursor offsets follow winit and are UTF-8
byte indices, not Unicode scalar indices. `:composition-end` includes
`:cancelled?`; committed insertion is the `:text-input` event. Focus transfer,
Escape, window blur, IME disable, and node removal explicitly cancel any live
composition. Platform IMEs differ in whether they emit Enabled/Disabled and in
their exact preedit sequence, so consumers must rely on the lifecycle contract
rather than a fixed event count.

当文本输入区域获得焦点后，winit IME 会映射为 `:ime-enabled`、
`:composition-start`、`:composition-update`、`:composition-end`、`:text-input`
与 `:ime-disabled`。composition 事件包含 `:text`、`:cursor-start`、
`:cursor-end`；cursor offset 遵循 winit，是 UTF-8 字节索引而非 Unicode scalar
索引。`:composition-end` 带 `:cancelled?`，最终提交文本由 `:text-input` 表示。
焦点转移、Escape、窗口失焦、IME disable 与节点卸载都会显式取消未完成 composition。
不同平台是否发送 Enabled/Disabled 及具体 preedit 序列可能不同，消费端应依赖生命周期
契约而非固定事件数量。

Run the bundled scene with `calcit ./calcit.cirru`, then click or drag the
"Pointer event demo" panel, hold a modifier, or press `I`. Two additional
focus areas demonstrate click focus, Tab/Shift+Tab traversal, IME input,
focus-scoped Enter, and a Shift+K shortcut that calls `focus!`. The callback
prints live nominal events to the Calcit terminal. Shift+P explicitly exports
the offscreen demo PNG. Shift+C writes the clipboard sample and Shift+V reads it
back into the visible demo status. The title/status line also shows the initial
system theme and changes its background/accent palette when the operating-system
theme changes. Press `T` to open the filtered native image chooser and `S` to
open the PNG save chooser; their selected/cancelled/failed results appear in the
visible status line.

运行 `calcit ./calcit.cirru` 后，点击或拖拽 “Pointer event demo” 面板、按住任意
modifier，或按下 `I`。新增的两个 focus area 还会实际演示点击聚焦、Tab/Shift+Tab、
IME 输入、焦点限定 Enter，以及调用 `focus!` 的 Shift+K 快捷键；callback 会把实时
nominal event 打印到 Calcit terminal。Shift+P 会显式导出离屏 demo PNG。
Shift+C 会写入剪贴板样例，Shift+V 会将其读回到可见 demo 状态。标题/状态行还会显示
初始系统主题，并在操作系统主题变化时切换背景与强调色。按下 `T` 会打开带图片过滤器的
原生选择器，按下 `S` 会打开 PNG 保存选择器；选中、取消或失败结果会显示在状态行。

- Rotate

`radius` is an angle in radians. Paint converts it to Skia's degree-based
canvas API while retaining radians in hit-test transforms, so drawing and
interaction share the same rotation.

`radius` 是以弧度表示的角度。Paint 会为 Skia 以 degree 为单位的 canvas API 做转换，
同时在命中 transform 中保留 radians，因此绘制与交互使用同一旋转。

```rust
Rotate {
  radius: f32,
}
```

- Translate

```rust
Translate {
  x: f32,
  y: f32,
}
```

- Scale

```rust
Scale {
  factor: f32,
}
```

### License

MIT
