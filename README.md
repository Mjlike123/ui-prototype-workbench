# TopTop UI 原型工作台

> 仓库名：`ui-prototype-workbench`（原 `ui-audit-tool`）

Kit 定义边界，本地 Agent 搭建功能原型，Skills 负责视觉、设计和交互验收，H5 与 iOS 运行时审计完成后续闭环。

完整项目边界、L1/L2/L3 架构和工作流见 [PROJECT.md](PROJECT.md)。

MVP CLI for checking iOS UI fidelity against a Figma frame and producing a Feishu/Lark-friendly issue report.

The first version is intentionally scoped to one manually opened page:

1. Open the target TopTop page on a connected iPhone.
2. Export or provide a normalized Lookin UI snapshot JSON.
3. Provide a Figma frame JSON, or a Figma URL with `FIGMA_TOKEN`.
4. Run the audit.
5. Import `out/lark-report.csv` into Feishu Sheets and attach/use the generated SVG annotations.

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
platform mappings, and Lookin audit coverage.

```bash
npm run portal:dev
```

Open `http://localhost:3000`. The portal remains useful without the audit
service; run `npm run ui` in a second terminal to show live profile status in
the audit center.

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

## Run The Sample

```bash
npm install
npm run audit -- --figma-json samples/figma-page.json --ui-json samples/lookin-page.json --out out
```

Outputs:

- `out/lark-report.csv`: one issue per row.
- `out/UI-001.svg`, `out/UI-002.svg`, ...: issue annotations.
- `out/summary.json`: machine-readable run summary.

## Open The Visual UI

```bash
npm run collector:build
npm run ui
```

Then open `http://localhost:4317`.

The UI provides:

- A Lookin-like hierarchy panel on the left.
- A phone canvas in the center with runtime UI frames and issue overlays.
- An issue list on the right.
- A `连接手机` button that calls the native Lookin collector.
- A `比较选中模块` button that checks only the selected UI container.
- A `导出问题` button that writes the current module's issues to `out/lark-report.csv` and SVG annotations.

For now, the UI loads normalized JSON files. By default:

- Figma JSON: `samples/figma-page.json`
- Lookin JSON: `samples/lookin-page.json`

Replace the input paths in the top bar when you have real exports.

## Connect A Phone Through LookinServer

Before using `连接手机`:

1. Install `Lookin.app` in `/Applications`.
2. Build the native bridge:

   ```bash
   npm run collector:build
   ```

3. Run a TopTop Debug/QA build that integrates `LookinServer`.
4. Connect the iPhone through USB and keep the target page open.
5. Start the visual UI:

   ```bash
   npm run ui
   ```

6. Open `http://localhost:4317` and click `连接手机`.

Optional fields:

- `Bundle ID`: limits collection to a specific app, for example `com.taptap.toptop`.
- `设备`: choose `真机 USB`, `模拟器`, or `自动`.

On success, the collector writes `captured/current-lookin.json` and refreshes the canvas.

Recommended review flow:

1. Click a UI container in the hierarchy tree or phone canvas.
2. Click `比较选中模块`.
3. Review only that module's issues.
4. Click `导出问题` to export the current module's issue sheet.

If connection fails, confirm:

- The TopTop build includes `LookinServer` and is not a Release/App Store build.
- The app is foregrounded and not paused at a breakpoint.
- The phone is trusted by this Mac.
- No other Lookin client is occupying the same app connection.

## Use Lookin's Native UI

For internal use, this repo also includes a modified Lookin client under `vendor/Lookin`.

It adds:

- A native `UI Audit` toolbar button and panel.
- Current selected-container and Figma Frame mapping.
- On-demand comparison; selecting a container never starts a full-page audit.
- Issue confirmation, reverse navigation to the Lookin node, and Feishu CSV export.
- `File -> Export UI Audit JSON...` as a selected-subtree diagnostic export.

Start the local service before opening the panel:

```bash
npm run lookin:build
npm run lookin:open
FIGMA_TOKEN=... npm run ui
npm run portal:dev
```

Open `http://localhost:3000/audit` and click `打开 Lookin`, then select a
container in Lookin, open `UI Audit`, and click `按 Kit 规范验收`. The default
flow identifies the iOS component and reads its Figma reference from the YAML
Profile, so no URL needs to be pasted. Paste a Figma Frame URL only for a
business-specific instance or generic-node comparison. Only checked/confirmed
issues are exported. Reopening the panel reloads the latest component Profiles
from the local Kit service.

### Component-driven audit

For known design-system components, choose `自动识别（推荐）` or explicitly
select `二级 Tab`. The audit service then uses the versioned profile in
`specs/components/secondary-tab.yaml` instead of reporting every internal
Figma Frame and iOS wrapper View.

The secondary Tab profile only checks:

- Container and button width/height.
- Text-to-background left/right padding.
- Gaps between adjacent tabs.
- Selected and unselected text/background colors.

Results are grouped by rule, so one rule produces at most one issue even when
several tabs are affected. `需确认` and `原始节点差异` are hidden by default and
can be enabled from the panel when diagnosing a component mapping.

See `docs/component-audit-spec.md` when adding another component standard.

See `docs/lookin-fork.md` for the build and usage details.

## Use Figma Directly

```bash
FIGMA_TOKEN=... npm run audit -- \
  --figma-url "https://www.figma.com/file/FILE_KEY/name?node-id=1-2" \
  --ui-json samples/lookin-page.json \
  --out out
```

The native panel reads the token only through the local service. As an
alternative to the environment variable, store it outside the repository:

```json
{ "figmaToken": "your-personal-access-token" }
```

## Feishu Sheet Columns

The CSV is shaped for a QA issue sheet:

- 页面
- 问题编号
- 问题截图
- 问题类型
- 问题描述
- 建议修复
- 设计值
- 实际值
- 偏差
- 匹配置信度
- Figma 节点 ID
- Lookin 节点 ID
- 设计版本
- 严重程度
- 状态
- 负责人

## Data Contracts

Runtime UI snapshots use `UiSnapshot` from `src/types.ts`. Figma data uses `FigmaDesign` from the same file.

Important fields:

- `localFrame`, `frame` / `frameToRoot`: local and absolute iOS point coordinates.
- `lookinOid` and `classChain`: stable Lookin identity and runtime class context.
- `text`: used for high-confidence matching.
- `accessibilityIdentifier`: recommended for critical controls.
- `color`, `backgroundColor`, font fields, `cornerRadius`, `safeArea`: style inputs.
- `screenshotData`: selected-container group screenshot used as evidence.

## Lookin Integration

See `docs/lookin-integration.md`.

The current CLI consumes normalized JSON through `LookinJsonCollector`. Production should replace that collector with either:

- a Lookin fork that exports JSON after refresh, or
- a headless collector that reuses the Lookin/LookinServer protocol.

## Checks Covered

- Size differences.
- Horizontal and vertical spacing differences.
- Edge, center and text-baseline alignment differences.
- Text mismatches.
- Font size/weight/line-height, color and corner-radius differences.
- Image size differences.
- Missing design nodes.
- Extra runtime nodes.

Thresholds can be tuned with:

```bash
npm run audit -- \
  --figma-json samples/figma-page.json \
  --ui-json samples/lookin-page.json \
  --out out \
  --size-pt 3 \
  --spacing-pt 4 \
  --alignment-pt 3
```
