# 网页设计与创意检索库

保留全部来源。按当前设计问题选择相关入口，不全库扫读。案例是独立设计的参考，不是复制授权。实际访问和演示的要求见主文件。

### 1.2 网站检索库

|设计问题|优先入口|实际检查|
|---|---|---|
|整站设计与作品集|[Framer Gallery](https://www.framer.com/community/gallery/)、[Recent](https://recent.design/)|从案例进入原站，比较首屏信息密度、照片与视频布局、移动端导航|
|3D 首屏与沉浸式交互|[Thrine](https://thrine.app/)、[React Bits](https://reactbits.dev/)|看实际 3D 场景和交互组件，检查触屏、首屏加载、静态替代和文字可读性|
|整页构图、产品气质|[Awwwards](https://www.awwwards.com/)、[Refero](https://refero.design/)、[Kombai Gallery](https://kombai.com/gallery/web/)|打开具体作品与原站，看首屏焦点、负空间、素材与主操作的位置|
|字体、配色、材质|[designmd.app](https://designmd.app/library)、[getdesign.md](https://getdesign.md/design-md)、[awesome-design-md](https://github.com/VoltAgent/awesome-design-md)|打开具体品牌规范并对照实际页面。仅文档不计入视觉案例|
|表单、导航、移动流程|[Kombai](https://kombai.com/gallery/)、[Mobbin](https://mobbin.com/)、[Refero](https://refero.design/)、[404s.design](https://404s.design/)|看同类任务的实际操作、反馈、错误恢复和返回路径|
|开场、滚动、视差、转场、微交互|[MotionSites 中文](https://motionsites.org/zh)、[MotionSites](https://motionsites.ai/)、[Awwwards](https://www.awwwards.com/)|操作演示或看录屏。记录触发、运动、落点、返回和中断。静态图不能证明动效|
|组件实现|[Web 组件库](web-components.md)；明确指定玻璃材质时另查 [液态玻璃](liquid-glass.md)|查同栈实例、源码、许可证、版本、降级条件|

**DESIGN.md 资源的用法**：awesome-design-md 是设计规范索引，具体条目可能跳转 getdesign.md，免费与付费内容并存。打开选中的实际规范与原站，仅借鉴适合本项目的可用设计参数；不要批量导入、照搬他人品牌或把第三方观察写成官方规范。按确认范围将有效参数固化到项目 DESIGN.md，已有规范优先；文档不当作真实组件源码或动效验证。

#### 创意网页重点检索方向

优先围绕以下七类体验找真实案例，按项目选择，避免把所有效果塞进同一页。保留上表全部来源和各平台组件库。以下是检索起点，每次使用时重新打开核验。

|类型|具体入口|演示时看什么|
|---|---|---|
|3D 首屏|[Thrine](https://thrine.app/)、[Depth Gallery](https://tympanus.net/Tutorials/DepthGallery/)|首屏能否看懂内容，镜头与指针如何联动|
|滚动穿梭|[Telescope Zoom](https://tympanus.net/Tutorials/TelescopeZoom/)|前进、倒退、快速滚动或跳过后能否准确定位|
|滚动视差|[Infinite Scroll Gallery](https://tympanus.net/Tutorials/InfiniteScrollGSAPGallery/)|前后景速度差、文字可读性、手机滚动|
|沉浸式交互|[Infinite Canvas](https://tympanus.net/Tutorials/InfiniteCanvas/)|拖拽探索、点击进入详情、返回原位置|
|创意转场|[GSAP Gallery](https://tympanus.net/Tutorials/InfiniteScrollGSAPGallery/)|列表与详情之间主体如何延续，能否中断|
|轮播画廊|[Circular Gallery](https://reactbits.dev/components/circular-gallery)、[Infinite Circular Gallery](https://tympanus.net/Tutorials/InfiniteCircularGallery/)|触摸滑动、惯性、选中状态和视频暂停|
|无限菜单|[Infinite Menu](https://www.reactbits.dev/components/infinite-menu)|拖动、聚焦、打开内容、键盘与普通列表替代|

用户要求总览时，首屏先让主线和入口一眼可见，用户主动进入后再展开动效。不要用强制滚动过场挡住内容。
