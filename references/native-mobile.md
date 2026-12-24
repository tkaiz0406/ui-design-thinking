# React Native 与原生移动端组件索引

候选入口并非安装清单。按项目栈查相应小节；核验当前版本、许可、维护状态和实际效果。

#### React Native

[Reanimated 上游仓库](https://github.com/software-mansion/react-native-reanimated)：已在上游 `main` 核对[示例源码目录](https://github.com/software-mansion/react-native-reanimated/tree/main/apps/common-app/src/apps/reanimated/examples)及下表七个文件／目录；接入时再切换到项目所用的 tag 核对。

| 能做出什么效果 | 查找目标 |
| --- | --- |
| 悬浮球拖动、松手吸边 | `ChatHeadsExample.tsx` |
| 半屏弹层、下滑关闭、回弹 | `BottomSheetExample.tsx`；生产候选 [Gorhom Bottom Sheet](https://github.com/gorhom/react-native-bottom-sheet) |
| 卡片展开、共享元素 | `SharedElementTransitions`；确认项目的 RN 架构与版本支持，不能仅凭示例就采用 |
| 双指缩放看大图 | `LightBoxExample.tsx` |
| 大标题收缩、吸顶与渐显 | `StickyHeaderExample.tsx` |
| 列表插入、删除、重排动画 | `LayoutAnimations`、`FlatListWithLayoutAnimationsExample.tsx` |
| 滑卡 / 发牌 | [Reanimated Carousel](https://github.com/dohooo/react-native-reanimated-carousel)，查 `example` 和 stack 布局 |
| 拖拽排序、让位 | [Draggable FlatList](https://github.com/computerjazz/react-native-draggable-flatlist)，查 `example` |
| 左滑删除 / 置顶 | [Swipe List View](https://github.com/jemise111/react-native-swipe-list-view)，查 `example` |
| 键盘顶起输入框 | [Keyboard Controller](https://github.com/kirillzyusko/react-native-keyboard-controller)，查 `example` 和官方安装文档 |

#### 原生 iOS / Android

| 能做出什么效果 | 仓库与定位 |
| --- | --- |
| iOS 共享元素、卡片过渡 | [Hero](https://github.com/HeroTransitions/Hero)，`Examples/` |
| iOS 滑动发牌 | [Koloda](https://github.com/Yalantis/Koloda)，`Example/` |
| iOS 卡片折叠与展开 | [FoldingCell](https://github.com/Ramotion/folding-cell) · [Expanding Collection](https://github.com/Ramotion/expanding-collection)，从 README 进入各自示例 |
| iOS 胶囊弹层 / 下拉关闭 | [PanModal](https://github.com/slackhq/PanModal) **已归档（2025-11-03 起只读）**，只参考动作结构，不加为依赖；[SPStorkController](https://github.com/IvanVorobei/SPStorkController) 仍在维护，从 README 进入示例 |
| SwiftUI 微交互 | [Open SwiftUI Animations](https://github.com/amosgyamfi/open-swiftui-animations)，从 README 选择示例和对应 Swift 文件 |
| Android 骨架屏与流光 | [AndroidVeil](https://github.com/skydoves/AndroidVeil)，先看 `app/`；[Shimmer Android](https://github.com/facebookarchive/shimmer-android) **已归档（Public archive）**，只参考实现思路，不要加为依赖 |
| Android 共享元素、MotionLayout | [Android Animation Samples](https://github.com/android/animation-samples)，按 `ActivitySceneTransitionBasic`、`GridToPager`、`Motion` 查 README 和源码 |
