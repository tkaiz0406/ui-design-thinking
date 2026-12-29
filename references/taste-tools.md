# Taste 辅助工具（按需读取，不替代本 Skill）

来源：[Leonxlnx/taste-skill v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0)，MIT。仅采用其独立布局辅助与本地浏览器检查脚本；不启用完整 Skill、Stop hook、自动 gate、整站模板或固定区块数量，不覆盖项目现有 DESIGN.md 和用户选择。

## 获取与调用
- 需要 Node.js 22+ 和 Chrome / Edge / Chromium。优先使用已准备的独立工具目录；Windows 当前本机放在 `$HOME/.local/share/ui-design-thinking-tools/taste-2.6.0/package/design-taste-frontend`（其他环境按需放置，不写死用户名）。
- 不存在时，按授权从[官方紧凑包](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/design-taste-frontend-2.6.0.zip)和[官方校验文件](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/SHA256SUMS.txt)核对 SHA-256，再解压到独立工具目录（不是 agents/skills 自动发现目录）。此版本包校验值：`9b7262eb51a2d6c08e924ccf037743f3dc72870dd9405ddf4d73c56a29e67c02`。保留上游 LICENSE；禁用任何自动 hooks，不执行安装脚本。不要单拷两个 .mjs，依赖库与资产必须保留。升级另核验版本与许可。
- 用户已认可布局时不重选。对未定布局，使用公开、非敏感的简短英文任务描述和相应 kind；中文内容实际排版仍需用真实中文在项目中测。示例（在项目工作目录中，将 <taste> 替换为工具目录）：
  `node "<taste>/scripts/style.mjs" dashboard "Fictional inventory dashboard with two balances" --seed 41 --json`
  选择有用的构图、主动作与留白关系，参考真实案例后再独立实现；不得直接套用输出的模板或把它算作已查案例、已复用组件。
- 实现以后，使用真实可访问的本地预览（可信本机 HTML 或 loopback 开发地址，仅项目构建目录）：
  `node "<taste>/scripts/look.mjs" "<本地 HTML 或 loopback URL>" --kind dashboard --quick --name review`
  kind 按场景用 site / product / place / portfolio / software / dashboard；完整版可加 --full，必要时 --edges。默认覆盖多尺寸；--quick 为 1440、390。读取 .taste-skill/look/review/ 的 report.json 与桌面、手机、overview.jpg，实际查看问题，而非只看退出码。
- **交互检查**：仅可信离线 HTML、虚构测试数据、无真实提交/付款/下载/外链/账号密码；可使用 `--task steps.json`（例：`[["tap","button"],["see","#msg","Updated"]]`）及需要的 `--motion task`。另依照本 Skill 检查实际源码调用、触屏打断、回退、减弱动效和真实设备，不以工具截图声称原版组件已接入。
- 保持截图、报告、测试数据私有，避免包含客户信息或凭据；网页脚本本身可能发请求，不将未经信任的页面交给工具。工具不能运行时，使用现有浏览器验收流程即可，不阻塞项目。

源文件：[style.mjs](https://github.com/Leonxlnx/taste-skill/blob/v2.6.0/skills/taste-skill/scripts/style.mjs)、[look.mjs](https://github.com/Leonxlnx/taste-skill/blob/v2.6.0/skills/taste-skill/scripts/look.mjs)、[安全说明](https://github.com/Leonxlnx/taste-skill/blob/v2.6.0/SECURITY.md)。
