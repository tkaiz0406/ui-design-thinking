# Flutter 组件、交互与真机验证

### Flutter 移动端：预览、真机、打包三道关

1. **模拟器做界面，不为每次改动打包。** 先用 `flutter devices` 确认目标，再以 `flutter run -d <device-id>` 启动调试。非结构性 Dart/UI 改动用热重载（终端 `r`）；需要重走启动流程或重置状态时用热重启（`R`）；原生插件、权限或平台代码有改动时停止并重跑。依据：[Flutter 热重载](https://docs.flutter.dev/tools/hot-reload)。
2. **至少走一次真实交互顺序。** 拿有代表性的列表数据，连续滚动、快速切页，检查按下就有反馈、拖动取消不误切、菜单收回原点；按系统返回键先退出弹层或回上一页，首页行为按项目约定。检查安全区、软键盘、大字体和减弱动画。没有对应控件就不强测。组件行为可用 widget test；登录、导航、相机等关键链路优先用设备集成测试或实操。参考：[Flutter 测试指南](https://docs.flutter.dev/testing/overview)。
3. **流畅度只在真机给结论。** 用 `flutter run --profile -d <device-id>` 和 DevTools Performance，比同一台真机、同一刷新率、同一数据和手势的改前改后，记录 UI / Raster 帧时与掉帧。先排查大范围重建、绘制、背景采样，再改最小区域；不要先换框架或试一排动效时长。模拟器截图、调试帧率和绘制调用数不能代替真机结果。参考：[Flutter 性能分析](https://docs.flutter.dev/perf/ui-performance)。
4. **打包是分发环节，不是预览环节。** 只在任务明确包含可安装交付时才签名打包；核对版本、签名及升级安装。没真机就写「未验证：真机跟手感／帧时」；没有环境时先交能完成的设计与验证，不把模拟器或浏览器标成真机。

#### Flutter

[gskinner Flutter Vignettes](https://github.com/gskinnerTeam/flutter_vignettes) · [各小样源码目录](https://github.com/gskinnerTeam/flutter_vignettes/tree/master/vignettes)。先从 README 相应卡片的 **View Code** 进入，再看该小样的 `lib/`。下表目录已在上游 `master` 核对。第三方库没有逐个运行；接入前检查依赖与平台兼容性。

| 能做出什么效果 | 优先搜索 |
| --- | --- |
| 商品详情放大、卡片生长 | `product_detail_zoom` / Product Detail Zoom |
| 登机牌式卡片折叠 | `ticket_fold` / Boarding Pass Cards |
| 下拉刷新与篮球动效 | `basketball_ptr` / Basketball Pull to Refresh（篮球，不是购物篮） |
| 列表视差 / 头图交互 | `parallax_travel_cards_hero`、`parallax_travel_cards_list` / Travel Cards |
| 滑动与粒子反馈 | `particle_swipe` / Inbox Swipe Particles |
| 选中项形变、底栏反馈 | `fluid_nav_bar`、`bubble_tab_bar`；不用玻璃时先看项目已有导航或官方 [Flutter NavigationBar](https://api.flutter.dev/flutter/material/NavigationBar-class.html)。 |
| FlClash 式浮动底栏、跟手滑块和玻璃层次 | [FlClash 页面接线](https://github.com/concord-net/FlClash/blob/main/lib/pages/home.dart)（`NavigationDock`）与 [prism_ui 上游](https://github.com/chen08209/prism_ui)（`NavigationDock`、`LiquidGlass`）。上游标为 GPL-3.0；默认只参考交互与渲染思路，授权未核清不复制、不集成。 |
| 列表与卡片细节 | `drink_rewards_list`、`constellations_list` / Liquid Rewards Cards 等展示 |

#### Prism UI（FlClash 原生 Flutter 设计系统，2026-12-22 核对）

- 原仓库：[chen08209/prism_ui](https://github.com/chen08209/prism_ui)；[Pub.dev 版本与接入](https://pub.dev/packages/prism_ui)（核对时 0.2.0）；[完整 API](https://pub.dev/documentation/prism_ui/latest/)；[FlClash 官网展示](https://concord-net.github.io/FlClash/)；[应用端架构与渲染说明](https://github.com/concord-net/FlClash/blob/main/.agents/architecture.md)。
- 基于 Flutter widgets 的独立组件系统，具有主题色、深浅模式与 iOS 风格交互。做 Flutter App 时先按需求查具体原版组件，不默认安装全库、不默认玻璃、不移植 WebGL/CSS 版本。官方 API 目录和关键源文件已查证，但未独立运行其组件展厅。
- GPL-3.0，见 [LICENSE](https://github.com/chen08209/prism_ui/blob/main/LICENSE) 与 [NOTICE](https://github.com/chen08209/prism_ui/blob/main/NOTICE)。分发前核验项目与依赖的许可兼容性；未确认时只参考交互行为和公开原理，不复制、移植源码或直接集成。许可兼容时才按官方依赖方式接入指定版本（例如 `flutter pub add prism_ui:0.2.0`），保留其运动、手势及反馈逻辑，按官方 Quick start 配置 PrismApp / ViewScope / UiLocalizations。

| 需求 | 原版定位 |
| --- | --- |
| 底部悬浮导航、跟手透镜、形变选中态 | [NavigationDock 源码](https://github.com/chen08209/prism_ui/blob/main/lib/navigation_dock.dart)；[API](https://pub.dev/documentation/prism_ui/latest/navigation_dock/) |
| 卡片展开进详情、退回原位置 | [OpenContainer 源码](https://github.com/chen08209/prism_ui/blob/main/lib/open_container.dart)；[API](https://pub.dev/documentation/prism_ui/latest/open_container/) |
| 页面过渡、手势返回、打断 | [page_transition](https://pub.dev/documentation/prism_ui/latest/page_transition/)、[drag_back](https://pub.dev/documentation/prism_ui/latest/drag_back/) |
| 半屏弹层、吸附、表单抽屉 | [sheet](https://pub.dev/documentation/prism_ui/latest/sheet/)、[snap_sheet](https://pub.dev/documentation/prism_ui/latest/snap_sheet/)、[form_sheet](https://pub.dev/documentation/prism_ui/latest/form_sheet/) |
| 弹出菜单、长按菜单 | [popup](https://pub.dev/documentation/prism_ui/latest/popup/)、[context_menu](https://pub.dev/documentation/prism_ui/latest/context_menu/) |
| 按压反馈、开关、分段选择与搜索 | [press_surface](https://pub.dev/documentation/prism_ui/latest/press_surface/)、[switch](https://pub.dev/documentation/prism_ui/latest/switch/)、[segmented_control](https://pub.dev/documentation/prism_ui/latest/segmented_control/)、[search_field](https://pub.dev/documentation/prism_ui/latest/search_field/) |
| 列表拖动排序、加载反馈 | [sortable](https://pub.dev/documentation/prism_ui/latest/sortable/)、[skeleton](https://pub.dev/documentation/prism_ui/latest/skeleton/) |
| 真液态玻璃、透镜采样、融合 | [liquid_glass.dart](https://github.com/chen08209/prism_ui/blob/main/lib/liquid_glass.dart)、[liquid_glass.frag](https://github.com/chen08209/prism_ui/blob/main/shaders/liquid_glass.frag)、[API](https://pub.dev/documentation/prism_ui/latest/liquid_glass/)；明确要求玻璃时读取 [液态玻璃专题](liquid-glass.md) |

选型例：整页采用已选的业务界面参考，保留布局与数据，不照搬低质量菜单或转场；单独对照 NavigationDock、OpenContainer 或 popup 的按压、滑动、打开、取消、返回。许可兼容且平台适配才采用原组件；否则从合法的同栈组件库选替代，并明确效果差异。玻璃性能优先查局部采样、复用背景捕获和限制重绘的原理，按上方真机验证流程实测，不以模糊滤镜冒充折射。
