# 液态玻璃专题

目录：官方规则与组件索引 · 整页布局 · 降级 · Web/WebView · Flutter · iOS · Android · 验收。

**玻璃不是默认皮肤。** 明确要玻璃才进入本专题：Web / React 优先 OneMoreThink；Flutter 走本文件的 Flutter 路线；SwiftUI / UIKit 或 Compose 走各自平台。已有 React + Capacitor 按 WebView 方案。不把某一平台的组件代码当另一平台的原版。

> 本专题是 2026-12-15 的资料快照。接入前核对当前官方文档、项目依赖和目标平台。版本、安装命令或平台限制有变化时注明差异，按已授权范围处理。以下规则仅适用于本专题；核对官方现行文档后再采用。用户未指定玻璃时不加载本文件。

### OneMoreThink 官方六条规则（仅 Web / React）

**官方给 Agent 的六条规则在 [llms.txt](https://liquidglass.onemorethink.dev/llms.txt)，接入前必须读一遍。** 下面这些是从那里抄来的硬规则：

1. **安装命令用组件页上给出的那条**：`shadcn@4.24.1`，**绝不用 `@latest`**。也可以从 [仓库](https://github.com/bilalgursen/liquid-glass/tree/main/src/components/liquid-glass) 原样复制文件。**不许重新实现、移植或"简化"引擎和着色器**——外观依赖它的确切常量。
2. **定制只能走文档列出的入口**：`className`、`bg-*`、`text-*`、`--glass-tint`。不改引擎。
3. **组件按动词选，功能不重叠**（见下面组件表）。
4. **环境要求**：React 19、Tailwind CSS v4、`@/` 别名指向源码目录。
5. **示例里的文案、数据、链接都是占位**：只抄它的调用方式（import、props、组合），标题、标签、示例数据和链接要换成用户自己的，**绝不把示例里的 URL 带进用户应用**。
6. **做整页（编辑器、仪表盘）而不是单个控件时，先读 [layout.md](https://liquidglass.onemorethink.dev/docs/layout.md)**。

### Web / React 组件索引快照

**按动词选，不要凭名字猜，也不要用这份清单代替组件页。** 实际清单以 [llms.txt](https://liquidglass.onemorethink.dev/llms.txt) 为准，接入前核对一次。

| 组件 | 动词 | 依赖 |
|---|---|---|
| GlassButton | press | UI SDK |
| GlassActionButton | merge | 零依赖 |
| GlassTabs | travel | UI SDK |
| GlassBadge | flow | 零依赖 |
| GlassSlideToConfirm | drag | 零依赖 |
| GlassCard | hold | 零依赖 |
| GlassButtonGroup | share | 零依赖 |
| RangeSlider | slide | UI SDK + `three` |
| Switch | flip | UI SDK + `three` |
| Checkbox | tick | UI SDK + `three` |
| GlassSelect | stretch | UI SDK |
| GlassDropdownMenu | open | UI SDK |
| GlassPopover | unfold | UI SDK |
| GlassMenu | grow | UI SDK |
| GlassSearch | find | UI SDK |
| GlassInput | type | UI SDK |
| GlassDialog | rise | UI SDK |
| GlassAccordion | part | 零依赖 |
| GlassToaster | arrive | UI SDK |
| `sweepPage`（函数，来自 `glass-sweep`） | turn | 零依赖 |

**随附组件**：`GlassPopup` 随 GlassSelect 提供，`GlassLens` 随 GlassTabs 提供——用于把效果套到自己的菜单、弹层或标签结构上。

**依赖说明**：「UI SDK」指 `@ui-sdk/core` + `@ui-sdk/react`，官方锁定版本 `0.1.0-beta.13`。**这是 beta，API 可能还会变**——交付时按需注明这一点。RangeSlider / Switch / Checkbox 从 `controls/` 导入，额外需要 `three`。其余组件零 npm 依赖。

**套件不带图标**：装工具栏前自己装一套图标库（示例用 `@hugeicons/react` + `@hugeicons/core-free-icons`）。传输和编辑类动作用图标并配 `aria-label`；用户要读的选项（标签、选项、主操作）用文字。

### 整页布局规则（来自 layout.md）

- **玻璃只给控件，面板保持普通元素**：按钮、工具栏、标签、滑块、菜单是玻璃；承载它们的面板（侧栏、检查器、时间轴）是你自己的普通标记。`GlassCard` 是内容小卡片，**不做布局盒子**。
- **每个页面只留一个 `GlassActionButton`**，给这个页面存在的那件事。
- **透明玻璃需要背后有东西可弯**：背后是平色空面板时会读成灰药丸，这时用 `material="tinted"` 加 `bg-*`。玻璃只看得见你的 DOM：背景色、线性与径向渐变、图片、文字、内联 SVG、单一渐变遮罩。**看不见阴影、`::before`/`::after`、锥形渐变、其他遮罩、旋转、CSS 滤镜。**
- **一行一个高度**：控件行 40 或 48 px，行内所有控件取能凑出这个高度的 `size`；**用 `size` 调密度，不缩放、不覆盖高度**。
- **玻璃按钮之间间距 8 px 是套件的规矩，不能改**；其他间距是起点，项目有间距 token 就用项目的。
- Badge 只放一个短词。

### 降级形态（出处：introduction.md「Browser support」）

**官方原话**（[introduction.md](https://liquidglass.onemorethink.dev/docs/introduction.md)）：玻璃需要 WebGL2，当前桌面和移动浏览器都有。**没有它、或首帧渲染之前，每个组件保留自己的纯 CSS 外观，绝不会变成空白方块。** 开启减少动态效果时弹簧停住、徽章文字停止。

**出处说明**：这条来自 introduction.md 的 Browser support 一节，**不在 llms.txt 的六条规则里**。组件页里还写了具体形态（Select 是普通磨砂列表、Dialog 是普通磨砂面板）——**这些是单个组件页的说法，接入前按你实际用的组件核对一次**。

**接入前实测**：目标环境的 WebGL2 支持情况必须实测，不要凭文档假设。

### 按平台证据选择实现与降级

**先定平台，按指定视觉目标、版本、许可和实际设备证据选择合适路径。** 有充分证据表明候选不兼容时可直接排除，不要求安装或试遍所有路径；不得为了省事未经许可换掉明确指定效果。

**记下尝试、差异和证据。** 不为省事跳过同栈原版；能确认不适用的路线直接写原因，不跨栈重写，不为一个次要效果层层加依赖。若同一设备测得明显卡顿，先保留动效语义并缩小采样范围；改变指定材质或原版动效，只在改变已确认的视觉方向或超出授权时重新确认受影响项。

#### 网页端（Web / H5 / 桌面浏览器）

1. **先评估原站组件本身**：逐条对最低要求（React 19、Tailwind v4、`@/` 别名、浏览器 WebGL2）。**不要凭猜测判定跑不了。** 支持就直接用——效果最好。
2. **按需评估原站的降级形态**：无 WebGL2 时组件自己回落纯 CSS 外观（见上面「降级形态」一节），保留玻璃语义。这算"试过原站"，先看够不够用。
3. **按需评估纯 CSS + SVG 置换滤镜**：`feDisplacementMap` + `backdrop-filter` 能做出真折射，但 `backdrop-filter: url()` **只有 Chromium 内核能渲染**，Safari / Firefox 不行。**用之前先实测目标浏览器**，并注明哪些浏览器拿不到折射。
4. **兼容性或实测证据表明更高保真方案不可行** → 按目标选择并如实说明降级。

##### 网页端打包成 App（WebView 方案）

**能用，但打包后跑在 WebView 里，条件比浏览器更严。** 打包前逐条核对，核对结果记录为验证证据。

| 检查项 | 事实 | 不满足时怎么办 |
|---|---|---|
| WebGL2 | 用实际 App 的 WebView 检查 `getContext('webgl2')` 可用性和组件实绘。Android 系统版本与 WebView 内核版本不是一回事。 | 不可用时如实记录组件 CSS 回落形态，核对最低支持环境。 |
| 硬件加速 | Android WebView 的 WebGL **依赖硬件加速**，`android:hardwareAccelerated="true"` 默认开启，但被显式关掉或设成软件渲染就没有 WebGL | 确认没被关掉；被关了要么打开，要么按降级交付 |
| WebView 版本 | 查项目实际 Capacitor 主版本的 [支持说明](https://capacitorjs.com/docs/android)，并在真机记录实际内核版本；不要拿模拟器或桌面 Chrome 的版本代替。 | 说明是否为旧内核、硬件加速或功能支持限制，再测目标设备。 |
| 打包工具 | Capacitor 用平台 WebView；Electron 随应用提供 Chromium；[Tauri 用平台 WebView](https://v2.tauri.app/reference/webview-versions/)，不是自带同一个 Chromium。 | 在最终运行容器验证。 |
| backdrop-filter | **Safari 18（2024-09）起已支持无前缀** `backdrop-filter`；Safari 9–17 只认 `-webkit-backdrop-filter` | **两条都写最稳**，值完全一致；老版本 Safari 和老 WebView 靠前缀那条生效 |
| 性能 | 原站**一个 WebGL2 上下文画页面上所有玻璃面**，Slider / Switch / Checkbox 各自再开一个 | 手机上玻璃控件数量要克制；实测滚动和开合有无掉帧 |

**打包后的验收必须在真机上做。** 模拟器、桌面浏览器都测不出 WebView 的真实表现。**没测过真机就写「未验证：真机 WebView」。**

#### 手机端 · Flutter

1. **先决定哪些地方需要真折射。** 静止底板先用该项目已有材质；选中滑块、菜单过渡等才考虑实时效果。固定区域不要因正文滚动每帧反复采样大块背景。若规格明确要求固定板也必须真折射，先按原版做同场景对比，再由用户决定是否局部换毛玻璃。
2. **按效果选同栈实现。** 普通磨砂可评估 Flutter [BackdropFilter](https://api.flutter.dev/flutter/widgets/BackdropFilter-class.html)，把滤镜裁到实际需要的范围；只模糊控件自己的内容时看 [ImageFiltered](https://api.flutter.dev/flutter/widgets/ImageFiltered-class.html)。磨砂不是折射；需要折射才评估兼容的 Flutter 玻璃实现，先核许可和目标设备。FlClash / prism_ui 的组件及源码见 [Flutter 原版组件索引](flutter.md#prism-uiflclash-原生-flutter-设计系统2026-12-22-核对)；授权兼容性未核清时只参考，不必装依赖；OneMoreThink 的 React / WebGL 代码不移植过来。
3. **验收取最容易掉帧的真实操作。** 同一屏反复滚动、连续切页、按住拖动、开关菜单及快速打断；真机 Profile 下确认 UI / Raster 帧时。交付注明哪里真折射、哪里合成磨砂、在什么设备验证过。

#### 手机端 · iOS（SwiftUI / UIKit）

**`Glass` / `glassEffect()` 最低要求 iOS 26.0**（iPadOS 26.0 / macOS 26.0 / Mac Catalyst 26.0 / tvOS 26.0 / watchOS 26.0 同）——出处：[Apple 官方 Glass 文档](https://developer.apple.com/cn/documentation/swiftui/glass)。**低于 iOS 26 没有这条路**，要在交付时写清最低系统版本。

1. **先用 Apple 官方 Liquid Glass API**：`glassEffect()`、`GlassEffectContainer`、`.buttonStyle(.glass)`、`Glass` 结构体（`clear` / `regular` / `.tint()` / `.interactive()`）。系统级实现，效果最好且随系统更新。文档：[将 Liquid Glass 应用于自定义视图](https://developer.apple.com/cn/documentation/swiftui/applying-liquid-glass-to-custom-views)，完整示例 [Landmarks 项目](https://developer.apple.com/cn/documentation/swiftui/landmarks-building-an-app-with-liquid-glass)。
2. **按需评估系统材质兜底**：`.ultraThinMaterial` / `.thinMaterial` 这类系统材质，Apple 官方提供的磨砂方案。
3. **按需评估第三方**：这里只放**玻璃或磨砂质感**的实现，**不要把转场库、弹层库当玻璃方案**（Hero 是共享元素转场、PanModal 是胶囊弹层，都不做玻璃）。
4. **兼容性或实测证据表明更高保真方案不可行** → 按目标选择并如实说明降级。

**注意：Apple 官方只提供原生 API，没有 Web 实现。** 网页端没有"Apple 官方源码"可试，跳过这一节并如实说明。

#### 手机端 · Android（Jetpack Compose）

**Android 没有官方的 Liquid Glass API，只能用底层积木拼。** 这一端要更早验证效果，别指望有现成方案。

**两条路差别很大，别混：**

- **[`RenderEffect`](https://developer.android.com/reference/android/graphics/RenderEffect)**：普通 blur 从 API 31 起，`createRuntimeShaderEffect` 从 API 33 起。**对 View / Modifier 本身做 blur 不等于背景模糊。** 未达 API 时做版本判断和明示的视觉兜底。
- **`RenderNode.setBackdropRenderEffect`（SDK 37.2 / Android 17 QPR2 新增）**：这个才是**背景模糊**——只采样并模糊它后面的内容，自身文字和图标保持清晰。官方演示用它做磨砂玻璃。**API 31 没有这条路。**

1. **优先评估 `setBackdropRenderEffect` 做背景模糊**（SDK 37.2+）：效果上限最高，但**低版本完全没有这条路**，要写清最低系统版本。
2. **按需评估 `RenderEffect` 系列**（API 31+）：能做自身模糊和着色器效果，配合 AGSL 可以拼出接近玻璃的质感。
3. **按需评估 Material 3 Expressive**：[Compose Material 3](https://developer.android.com/develop/ui/compose/designsystems/material3) 1.5.0 起 M3 Expressive 已转正，含形状变形按钮、浮动工具栏、波浪进度等。质感统一但不是玻璃折射。
4. **按需评估第三方库**：先查最后提交时间和是否归档，再决定用不用。
5. **兼容性或实测证据表明更高保真方案不可行** → 按目标选择并如实说明降级。

**Android 端必须写清最低系统版本**：SDK 37.2 以下没有背景模糊这条路，API 31 以下 `RenderEffect` 整体不生效。

**降级必须说明**：写清实际尝试或基于证据排除的路线及原因、最终回落到什么形态、用户会看到什么差别。**不能悄悄降级，不能用一句"环境不支持"带过。**

### 验收时的两个提醒

- **减弱动效**优先沿用原版机制。开启系统减弱动效设置后，实测页面和自定义过渡能否正常操作。仅有文档说明时标记「未验证」，不要重复实现原版已有的降级。
- **降级形态要如实写进交付说明**。目标环境不支持 WebGL2 时，写明「该组件回落到纯 CSS 外观」，不要写"已验证折射效果"。没实测的写「未验证：<具体项>」。
