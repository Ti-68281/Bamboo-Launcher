# AGENTS.md · Bamboo 竹启动器

> 本文件是 Bamboo 项目的唯一工程约束入口。任何 AI / 人类协作者在改代码前必须先读本文件；规则冲突时，以本文件为准。
>
> 当前版本：**1.0.2**（Windows x64 / Electron 桌面端）

## 1. 项目事实

- 产品：Bamboo 竹启动器，Minecraft Java 版启动器。
- 技术栈：Electron 37、React 19、TypeScript、Zustand、electron-vite 4、Vite 7。
- Minecraft 核心：`@xmcl/core@2.13.0`、`@xmcl/installer@5.4.0`、`@xmcl/user@4.4.2`。
- 包管理：pnpm；**`undici` 必须固定 6.0.1**（见 `pnpm-workspace.yaml` 的 overrides），不要删除。
- 目标平台：Windows 10/11 x64。无边框窗口 + 毛玻璃，UI 语言为简体中文。
- 发布渠道：GitHub `Ti-68281/Bamboo-Launcher`；官网 `https://bamboo.xbkjz.icu/`。

## 2. 目录与职责

```text
src/
  main/                 Electron 主进程；只处理系统能力、IPC、文件与网络
    services/           账户、Java、Minecraft、Mod、整合包、更新、皮肤桥
    store.ts            本地 JSON 状态与路径模型
    jobs.ts             后台任务与进度事件（必须节流）
    ipc.ts              IPC 注册与 service 组装
  preload/              contextBridge，仅暴露 BambooApi
  renderer/             React 页面与组件
    components/         可复用组件
    pages/              页面级模块
    styles/             全局与页面 CSS
  shared/types.ts       main / preload / renderer 共享契约
scripts/                构建、打包、截图、集成测试脚本
docs/                   调研、验证、发布说明、截图
resources/              图标与便携版说明
.github/                不提交构建产物
```

- **禁止**把业务逻辑写进 `preload` 或 `renderer` 的 `window` 全局。
- **禁止**在 renderer 直接读写文件、执行命令、保存 token。
- 主进程服务不得依赖 React；renderer 不得 import `src/main`。
- 修改共享类型时必须同步 `src/shared/types.ts`、`preload`、`ipc` 三处，typecheck 通过。

## 3. 六条长期维护规矩

### 规矩一：AGENTS.md 是唯一信息源

1. 颜色、字号、间距、圆角、动画曲线必须来自 `:root` CSS 变量或既有类，不得在页面里新造一套。
2. 每个新功能必须同时更新：本文件（如影响架构/红线）、`docs/VERIFICATION.md`（验证方式）、`README.md`（用户可见行为）。
3. 删除旧方案时必须删文档、旧 fallback、旧样式与旧 IPC，禁止“留着以后可能用”。
4. 发现同类 Bug 第二次出现，立刻把根因与防回归规则写进本文件。

### 规矩二：先查开源，再出人看得懂的方案

1. 涉及下载器、压缩包、版本解析、OAuth、Yggdrasil、Minecraft 启动参数等底层逻辑，先查 `@xmcl/*` 或成熟 MIT/Apache-2.0 库，优先复用。
2. 改动超过 3 个文件，或涉及安装/启动/账户/数据目录时，先写方案，必须包含：
   - UI 与交互变化；
   - 实现思路与改动文件清单；
   - 异常边界（断网、磁盘满、路径不可写、进程崩溃、重复点击）；
   - 验收方式（真实安装/启动/重启恢复）。
3. 不允许只复述需求；必须说明为什么这样改、失败时用户看到什么。
4. 修复 Bug 连续两轮无效时，停止堆补丁，换排查路径或缩小范围。

### 规矩三：Git 分支隔离，main 永远可运行

1. `main` 只接受已验证代码；功能/修复使用 `feat/*`、`fix/*` 分支。
2. 多任务并行使用 `git worktree add ../bamboo-<task> -b <branch>`，禁止在同一目录同时改两套逻辑。
3. 提交前必须：
   - `pnpm typecheck`
   - `pnpm build`
   - 与改动相关的真实路径验证
4. 不提交：`node_modules/`、`out/`、`release/`、`.tools/`、`.pnpm-store/`、`.pack/`、`*.log`、任何 token/`.env`、`BambooData/`、测试数据目录。
5. 提交信息用一类一事，例如：
   - `fix(install): create instance after core and preserve partial install`
   - `feat(settings): allow custom instance directory`
   - `style(ui): raise readable font floor`
6. 发布前打 tag（`v1.0.2`），同时上传 Release 资产；**源码、tag、安装包三者必须对应同一提交**。

### 规矩四：测试分层瘦身，拒绝形式主义

1. 不写“1+1=2”式纯常量单测；测试必须覆盖真实风险：路径、进度、恢复、权限、异常。
2. 只跑与当前模块相关的测试；全量回归放在合并前。
3. 安装/启动类改动至少验证：
   - 全新目录安装原版核心；
   - 断网/中断后重启，版本与实例状态可解释、可恢复；
   - 有实例时启动一次（或明确说明为什么无法在本机验证）。
4. UI/动效/排版必须给出本地预览方式，由人眼验收；自动截图仅用于防白屏与回归对比。
5. 不允许用无限重试、`catch {}` 静默吞错、假进度来“让测试变绿”。

### 规矩五：单文件千行红线与模块化

1. **新文件**：`.ts` / `.tsx` / `.js` / `.mjs` / `.css` 不得超过 **1000 行**；超过必须按职责拆分。
2. **现有大文件**（`styles/global.css`、`styles/pages.css`）是历史遗留；不得继续无脑堆入，触碰相关区块时优先抽离到 `styles/modules/*.css`，逐步降到 1000 行以内。
3. 一个模块只负责一件事：`InstallService` 不负责 UI 文案，页面组件不直接计算版本依赖。
4. 新增组件前先搜索 `components/` 与 `styles/`，禁止复制一份“长得差不多”的实现。
5. 删除未引用的函数、样式、类型、测试与资源；重构后必须清理旧入口。

### 规矩六：内容“三删”，把审美写进代码

1. **删装饰性 Emoji**：标题、按钮、正文中不出现 Emoji；仅日期/分类等固定元数据可使用既有小图标。
2. **删大面积渐变与炫光**：卡片、按钮用纯色 + 明度差 + 细边框；毛玻璃只允许用于全局背景层。
3. **删多余说明小字**：控件自身能说清的，不在下方再垫一行解释；必须解释的，做进 `title`、帮助弹层或空状态，而不是常驻灰字。
4. 字号纪律（本项目的可读性红线）：
   - 正文/说明不得小于 **11px**；关键操作与表单标签不小于 **12px**；页面标题不小于 **24px**。
   - 字号只能升不能为了“精致”降到 7–9px；如确需小号（时间戳、版本号），不得低于 **10px**。
   - 不允许用 `opacity` 低于 0.55 的正文来制造“高级灰”。
5. 侧栏、标题栏、按钮的图标/文字在展开收起动画中不得发生横向跳动；动画只改变宽度、透明度与裁切，图标轴线保持固定。
6. 所有可点击元素必须有 hover/active/focus-visible 反馈；窗口控制按钮必须有明确 `aria-label` 与 `title`。

## 4. 安装与实例的业务不变量

这是当前版本最重要的回归区，修改前先读：

1. **核心成功 ≠ 实例存在**：安装核心后必须尽早创建实例；加载器失败不能把已完成的原版核心变成“版本已安装但实例列表为空”。
2. **实例创建必须落盘**：`createInstanceRecord` 成功后 `store.save()` 必须 await；失败要明确报错，不能只改内存。
3. **进度必须单调**：进度条不得因 xmcl 子任务重置而回退；`JobManager` 与服务层都要做单调钳制。
4. **取消/失败要可恢复**：用户中断或崩溃后，重开应用必须能从“已下载文件 + 已有实例/待恢复记录”继续，不允许无限卡死。
5. **保存位置显式**：安装时必须允许选择实例目录；目录必须校验绝对路径、可写、不能指向版本库内部。默认使用 `<dataRoot>/instances`。
6. **主进程不能被下载事件拖死**：进度事件必须节流；任何高频回调不得直接触发 React 全量刷新或 `structuredClone`。
7. **下载源可回退**：官方源失败时使用 BMCLAPI；错误要给用户可读原因，不得吞掉。

## 5. 常用命令

```powershell
pnpm install
pnpm dev                 # Electron + renderer 开发
pnpm typecheck
pnpm build
pnpm package:portable    # 生成 release/Bamboo-Portable + zip
node scripts/capture-ui.mjs
```

- 需要 Electron 沙箱兼容时：`electron.exe . --no-sandbox`。
- 本机数据目录异常时可用 `BAMBOO_USER_DATA=<绝对路径>` 隔离测试；不要写入仓库。
- 发布：`node scripts/publish-github.mjs` 或 `scripts/publish-github.ps1`；token 只从环境变量读取，禁止落盘/提交。

## 6. 验收清单（每个版本）

- [ ] `pnpm typecheck` 与 `pnpm build` 通过。
- [ ] 安装页可选择实例保存位置，并真正写入该路径。
- [ ] 全新安装原版核心后实例出现；加载器失败仍有可启动实例。
- [ ] 安装中进度不倒退；主界面不冻结；重启后状态可解释。
- [ ] 侧栏展开/收起无图标、Logo、头像横向跳动。
- [ ] 冷启动默认进入首页。
- [ ] 正文/说明字号不低于 11px（关键标签 12px）。
- [ ] 无控制台报错、无遗漏 token、无构建产物入库。
- [ ] GitHub 源码、tag、Release 资产版本一致。

## 7. 当前版本的重点回归点（v1.0.2）

1. 下载/安装：progress 单调、实例尽早创建、加载器失败保留原版实例、可恢复。
2. 自定义实例目录：选择文件夹、绝对路径校验、写入后实例可见。
3. 字号：皮肤页、设置页、说明文本不小于 11px。
4. 侧栏：收起动画期间图标/Logo/头像固定。
5. 启动：无论上次停留页面，冷启动进入首页。
