# Web/H5 组件与业务组合

**这是 Web/H5 常用索引。链接随时间会漂移，最后核对日期：2026-12-15。接入前若发现链接失效，从仓库 README 或按关键词搜索回查。**

**索引只给入口和定位，具体源码要去官方文档和仓库里读。索引没覆盖的（小程序、HarmonyOS、桌面端等），自己去搜同技术栈的成熟组件，记录实际采用的来源。**

以下是默认候选，不是安装清单。优先查当前项目已装的版本和组件；用户指定来源时优先用指定来源。示例仓库用来复现交互，生产依赖要另外检查版本、授权、可维护性与无障碍；接入前先看仓库最后一次提交时间和是否已归档。**没有找到实际实现，不得写「已采用原版」。**

#### Web / H5（网页项目优先从这里找）

| 能做出什么效果 | 官方入口与源码定位 |
| --- | --- |
| 液态玻璃主题 | [OneMoreThink：AI 入口](https://liquidglass.onemorethink.dev/docs/ai) · [安装说明](https://liquidglass.onemorethink.dev/docs/installation.md) · [文档索引](https://liquidglass.onemorethink.dev/llms.txt) · [组件注册表](https://liquidglass.onemorethink.dev/r/liquid-glass.json)。先查整页布局指南，再按原站组件页或注册表逐个查（组件远不止 Tabs / Menu / Input / Dialog 这几个）；这是玻璃主题专用来源，不是所有项目的默认皮肤。 |
| 按钮长出菜单再收回、卡片展开和布局转场 | [Motion Primitives](https://github.com/ibelick/motion-primitives) · [Morphing Popover 示例](https://motion-primitives.com/docs/morphing-popover)。安装用 `npx motion-primitives@latest add <组件名>`（如 `morphing-popover`），CLI 还有 `list` 可列出全部组件；再读组件文档确认依赖和参数；不把普通淡入弹层当作同款。 |
| 局部视觉反馈、按钮/卡片/文字动效 | [Magic UI](https://github.com/magicuidesign/magicui) · [组件目录](https://magicui.design/docs/components)。通过具体组件页找安装入口或复制源码；仓库先看 `apps/www`，不假定根目录有固定注册表。 |
| 拖拽、键盘排序、列表让位 | [dnd-kit](https://github.com/clauderic/dnd-kit) 查 sortable / keyboard 示例；非 React 的 DOM 列表参考 [SortableJS](https://github.com/SortableJS/Sortable) 的 README 示例，键盘与触屏另验。 |
| 弹簧、回弹、共享布局 | [Motion](https://github.com/motiondivision/motion) · [React transition 文档](https://motion.dev/docs/react-transitions)，用于补组件缺的动画逻辑。项目若已有动画引擎，先复用。 |
| 简单进出场 | [Animate.css](https://github.com/animate-css/animate.css)。从 README 查动画名；用于简单效果，不代替手势或共享元素。 |

Web/H5 与小程序不能直接划等号。小程序先验证目标运行时是否支持相关 DOM、CSS 和手势 API；不支持时只参考动作结构。

#### 创意动效组件：官方示例与接入索引（2026-12-22 核对）

这些是候选而非必装清单。先打开实际组件的 Preview，按页面需要选择；获准使用且兼容的效果**必须直接复用官方实现及参数**，不能自行仿写再比效果。选定后查具体源码和依赖、运行原版，再接入目标工程。

| 场景 | 官方示例 / 接入 |
| --- | --- |
| React Bits：磁吸、粒子背景 | [Magnet](https://reactbits.dev/animations/magnet) `npx shadcn@latest add @react-bits/Magnet-TS-TW`；[Particles](https://www.reactbits.dev/backgrounds/particles) `npx shadcn@latest add @react-bits/Particles-TS-TW`；[源码与接入](https://github.com/DavidHDev/react-bits)。按项目选 TS/JS、CSS/Tailwind 变体。 |
| Aceternity UI：3D 卡片倾斜 | [3D Card Effect](https://ui.aceternity.com/components/3d-card-effect) `npx shadcn@latest add @aceternity/3d-card`；[原始注册表](https://ui.aceternity.com/registry/3d-card.json)；[组件目录](https://ui.aceternity.com/ai-recommendations)，[安装](https://ui.aceternity.com/components/cli)。区分免费和 Pro。 |
| Motion Primitives：按钮长成弹层、共享布局 | [Morphing Popover](https://motion-primitives.com/docs/morphing-popover) `npx motion-primitives@latest add morphing-popover`；[Morphing Dialog](https://motion-primitives.com/docs/morphing-dialog) `npx motion-primitives@latest add morphing-dialog`。 |
| Cult UI：金属按钮、表单动效 | [Metal Button](https://www.cult-ui.com/docs/components/metal-button) `npx shadcn@latest add https://cult-ui.com/r/metal-button.json`；[Direction Aware Tabs 注册表源码](https://www.cult-ui.com/r/direction-aware-tabs.json)；[Halo Button](https://www.cult-ui.com/docs/components/halo-button) `npx shadcn@latest add @cult-ui/halo-button`；[机器可读文档](https://www.cult-ui.com/docs/llms)。 |
| Animate UI：点击水波纹、粒子反馈 | [Ripple Button](https://animate-ui.com/docs/primitives/animate-ui/ripple-button)、[Click](https://animate-ui.com/docs/primitives/animate-ui/click)；当前版 `npm install @animate-ui/react motion`；[源码](https://github.com/imskyleen/animate-ui)。旧版 v1 路径/接口不要混用。 |
| Libraries.dev：流光边框、AI 思考球、果冻形变、液态金属、像素粒子加载 | [Beam](https://libraries.dev/beam) `npm install border-beam`；[Orbs](https://libraries.dev/orbs) `npm install thinking-orbs`；[Gooey](https://libraries.dev/gooey) `npm install liquid-gooey`；[Metal](https://libraries.dev/metal) `npm install metal-fx`（WebGL2）；[Image](https://libraries.dev/image) `npm install img-fx three`；[官方接入目录](https://libraries.dev/how-to-use)、[源码](https://github.com/Jakubantalik/Libraries.dev)。 |

**源码获取**：已有 shadcn 的 React 项目优先用 [官方 MCP](https://ui.shadcn.com/docs/mcp) 或 CLI `search` / `view` 查注册表，审阅目标文件、依赖、许可后 `add`；若无 MCP 则用 CLI、官方文档的代码或 npm 包。不是所有库都走 registry。按官方版本/许可使用，保留锁文件；初始化时合并已有配置，不覆盖无关配置、不强制迁栈。React Bits、Animate UI 的 Commons Clause 等附加许可与 Aceternity 免费/Pro 边界须核对；Libraries.dev 免费 npm 库 MIT，Pro 配置/模型另有许可。不抓取付费源码或整库重新分发。

**接入小样**：根据官方 API 写成的最小用法（需装对应包；busy/open 是业务状态；接入前重新核对所锁版本。Gooey 展开时的子项应绝对定位，关闭时重叠、透明按钮背景，让原版滤镜承担形变）。

```tsx
import { BorderBeam } from 'border-beam';
import { ThinkingOrb } from 'thinking-orbs';
import { MetalFx } from 'metal-fx';
// 流光包裹真实任务状态、思考球和金属按钮。
<BorderBeam active={busy} strength={0.65}><div>任务状态</div></BorderBeam>
<ThinkingOrb state="searching" size={64} theme="dark" paused={!busy} />
<MetalFx preset="silver" strength={0.85} theme="dark"><button>开始</button></MetalFx>
```

```tsx
import { RippleButton, RippleButtonRipples } from '@animate-ui/react/primitives/buttons/ripple';
<RippleButton tapScale={0.97} className="rounded-lg px-4 py-2">
  <RippleButtonRipples color="#777" />确认
</RippleButton>
```

```tsx
import { Liquid } from 'liquid-gooey';
<Liquid blur={8} contrast={18} fill="#fff">
  <Liquid.Item x={0} y={open ? -56 : 0} transition="bouncy"><button>工具</button></Liquid.Item>
  <Liquid.Item x={0} y={0}><button onClick={() => setOpen(!open)}>菜单</button></Liquid.Item>
</Liquid>
```

先在独立小样运行原实现，确认效果与触发、起点、回弹、打断、落点，再绑定业务状态。记录原站深链接、实际源文件/registry/包版本及许可、目标工程中的 import/调用处或复制文件与差异、原小样及目标页测试结果；对照锁文件和真实渲染证明源码实际使用，不能只列链接或依赖；桌面/触摸、减弱动效与 WebGL2 不可用时的交互降级均按项目风险检查，不把降级当同款效果。无需把所有效果塞进同一页面。

**独立展厅基准（2026-12-22）**：React 19.3.1、Motion 15.0.3、metal-fx 2.0.11、border-beam 1.4.1、thinking-orbs 0.3.2、liquid-gooey 0.2.2、@animate-ui/react 2.5.2；另取 Aceternity 3D Card、Cult Direction Aware Tabs、[React Bits Particles 原始 JSX/CSS](https://github.com/DavidHDev/react-bits/tree/main/src/content/Backgrounds/Particles)、[Motion Primitives Morphing Popover 原实现](https://github.com/ibelick/motion-primitives/blob/main/components/core/morphing-popover.tsx)。Popover 的外部点击辅助 hook 路径失效，独立展厅用小型适配器，原形变动画不改。云端已有 9 个原组件集成；构建通过、Ripple 点击、Tabs 切换、Popover、Gooey 展开、3D Card 变换、Beam 颜色、Orb 可见性已验证；Metal 和 Particles 因云浏览器 WebGL2 不可用，仅验证降级提示，不能声称原 GPU 效果已实测。真实设备另验。

#### 业务组合：复用动作原语，业务逻辑留在项目

- 分类联动：拆为分类导航、内容滚动与选中状态同步，验证手动滚动和点击跳转不会互相抢状态。
- 飞入购物车：分别处理商品起点、购物车落点、路径与数量反馈；真实的添加状态独立于动画，动画跳过也要正确。
- 下拉二楼：分别定义普通刷新和跨阈值进入，以及取消、回退和无手势入口。只选适合平台的手势／滚动部件，不整段照搬。
- 骨架屏：按区块占位而不是整页转圈，骨架尺寸和真实内容一致，加载完不跳动。
- 轻反馈（Toast / Snackbar）：成功、失败、撤销各用哪种；失败要能看懂原因，可撤销的操作给一个够看清的撤销窗口（**参考值 5 秒左右，按场景调整**）。
- 表单校验：什么时候提示（失焦还是提交）、提示放在字段下方还是顶部、出错时保留已填内容。
- 点赞、收藏、关注：先本地更新还是等接口返回，失败怎么回滚，数字是否同步。
- 上传与进度：进度条还是环形、失败能否重试、能否取消。
