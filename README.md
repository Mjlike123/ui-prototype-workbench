# TopTop UI 原型工作台

> 仓库名：`ui-prototype-workbench`（原 `ui-audit-tool`）

Kit 定义边界，本地 Agent 搭建功能原型，Skills 协助视觉、规范和交互验收。

完整项目边界、L1/L2/L3 架构和工作流见 [PROJECT.md](PROJECT.md)。

## 可复用的设计与交付成果

项目围绕一条可验证的流程展开：AI 理解原型和业务状态，复用设计系统生成可编辑的 Figma 稿，再通过 Code Connect 和目标工程的运行验收核对代码还原。以下资产可以在 Figma、本地 Agent 和研发仓库中持续使用。

| 沉淀方向 | 保留什么 | 对团队的价值 |
| --- | --- | --- |
| AI 可读取的设计系统 | 组件用途、变体、状态、语义 Token、交互规则及 Figma 来源。见 [组件契约](specs/components/)、[视觉基础](specs/foundations/)和[交互规范](specs/interactions/)。 | 设计师和 Agent 可以按同一套规范选型，换工具或新开会话也能复用。 |
| 原型理解与出稿工作流 | 从 PRD、原型或截图提取页面、操作路径和关键状态，记录待确认问题，再匹配组件并生成可编辑稿。 | 在出稿前发现漏掉的状态或业务条件，让产品和设计更容易对齐。 |
| Figma 到代码的映射 | 按目标端记录主组件、变体、Code Connect 映射、代码属性、适用版本和运行验证。见[平台映射](specs/platform-mappings/)。 | 研发和 Agent 能定位可复用的代码，并区分已登记映射与已在目标工程验证的实现。 |
| 可复用的业务交互模式 | 将列表、消息、半屏浮层等整理成案例，附确认稿、关键状态、适用范围及例外。 | 相似需求可以沿用经过评审的模式，减少重复讨论。 |
| 设计与研发交付包 | 把需求版本、原型、确认画板、关键状态、组件和 Token、目标端与验收证据串在一份记录里。 | 产品、设计和研发共用同一份交付基准，方便接手和回溯。 |
| AI 出稿与代码还原的评测样本 | 保存真实任务的原始输入、确认稿、目标端截图和人工修订记录。 | 更换模型、调整 Skill 或更新 Kit 后，可以复跑同一任务，比较状态覆盖、组件复用、构建和还原差异。 |

优先选一条已有确认稿、部分组件已有 Code Connect 映射的 TopTop 流程，留下一份从原型、状态清单和组件匹配到 Figma 稿、可运行代码与差异记录的完整样板。样板可同时用于操作培训、研发验收和 AI 回归评测。 [项目工作流](PROJECT.md#核心工作流) · [验证说明](docs/design-mvp-verification.md)

## TopTop Design System Portal

The same repository now includes a standalone internal Next.js portal under
`apps/design-system-portal`. It presents the shared visual foundations,
component contracts, React reference previews, interaction patterns,
and platform mappings.

```bash
npm run portal:dev
```

Open `http://localhost:3000`.

外网协作模式下，Portal 只提供 Kit、预览、Catalog API 和 Skill 使用方式；推理与代码修改运行在用户本机 Cursor。入门页：`/getting-started`。

部署边界与门禁见 [docs/portal-deploy.md](docs/portal-deploy.md)。

### Agent Kit

```bash
npm run skill:sync-specs
npm run skill:check
npm run check:kit
```

- `toptop-design-bundle`：统一入口与 Skill 路由
- `toptop-prototype-studio`：Kit 不完整时使用基础原语和创意模块搭建混合原型
- `toptop-design-system`：使用较完整 Kit 严格实现页面
- `toptop-design-review`：只读检查视觉、规范和交互逻辑

### 原型预览与验证

搭建 → 预览 → 审查的最小路径：

```bash
npm run portal:dev   # http://localhost:3000/canvas 原型预览目录
npm run verify:mvp   # 契约 + 单测门禁
```

`/canvas` 集中预览本地 Agent 已搭建的可运行原型路由，支持主题、设备尺寸与缩放；新页面需登记到预览目录后才会出现。

整页截图的本地视觉走查入口：`http://localhost:3000/audit/visual`。该工作台提供标注、平铺、透明叠加与 PNG / Markdown / JSON 导出；基础像素结果不作为自动验收门禁。

说明与逐步验证：[docs/design-mvp-verification.md](docs/design-mvp-verification.md)

Before publishing spec changes:

```bash
npm run specs:validate
npm run portal:test
npm run portal:build
```

Figma synchronization only writes generated cache and never overwrites
hand-authored YAML or MDX:

```bash
npm run figma:sync -- --dry-run
```
