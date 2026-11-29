# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目定位

「轻记」笔记小程序：uni-app + Vue 3 + TypeScript + Vite。**最终目标端是微信小程序**，H5 只用于快速预览交互与样式。前后端分离，本仓库只含前端；后端在 `../xTx-server/`，跨端协作规则见根目录 `../CLAUDE.md`。

**规则权威不是本文件**：动手前先读 `AGENTS.md`（AI 规则与硬约束）与 `RUNNING.md`（运行细节、已验证项、踩坑过程）。本文件只提供命令与需要跨多个文件才能看懂的结构。

## 常用命令

包管理器固定 **npm**（锁文件 `package-lock.json`），不要引入 pnpm/yarn 的第二份锁文件。

```bash
npm install
npm run dev:h5            # H5 预览（只调交互/样式，不等于小程序通过）
npm run dev:mp-weixin     # 持续编译 → dist/dev/mp-weixin
npm run build:mp-weixin   # 生产构建 → dist/build/mp-weixin
npm test                  # vitest 全量（纯 TS 模块，node 环境）
npx vitest run tests/parser.test.ts   # 只跑单个测试文件
npm run type-check        # vue-tsc --noEmit
npm run lint              # ESLint flat config（含类型感知规则）
```

微信开发者工具**必须打开 `dist/dev/mp-weixin`**，不是仓库根目录（否则「找不到 app.json」）。

**Vue 必须钉在 3.4.21，`overrides.vue-router` 必须是 4.5.1**：放宽任一约束会让 npm 在 `@dcloudio/uni-h5/node_modules/` 下再装一套 Vue 3.5.x，小程序运行时直接崩。不要「顺手升级」。

## 先读哪些文档

| 文件 | 作用 |
|---|---|
| `AGENTS.md` | 改代码前必读的规则：原生组件、样式令牌、图标、分页、字典等 |
| `RUNNING.md` | 编辑器键盘/布局、图标字体生成、环境与常见问题的完整来龙去脉 |
| `docs/api/api-contract.md` | 前后端唯一人工契约清单，与后端仓库同名文件保持同步 |
| `.workbuddy/memory/` | 按日追加的工作记录（改了什么、为什么） |

## 架构

### 页面与路由

`src/pages.json` 是唯一路由表（**不是 Vue Router**）。6 个页面：`list`（首页）、`detail`、`editor`、`search`、`mine`、`recycle`；tabBar 只有「笔记 / 我的」两个 tab。新增页要同时注册到 `pages.json`。

跨 tab 传参受限（`switchTab` 不能带 query）：`src/utils/store/listFilter.ts` 是「我的页标签 chip → 首页筛选」的登记/消费小桥（`requestFilter` / `consumePendingFilter`，读一次即清）。

### API 分层（`src/api/`）

页面只从 `src/api/index.ts` 导入领域函数，不直接碰底层：

```
config.ts     USE_MOCK / BASE_URL / TIMEOUT
types.ts      手写 DTO（无 codegen；后端是契约权威方）
pagination.ts 分页参数归一化（唯一入口）
client.ts     uni.request 传输 + R{code,msg,data} 拆壳（不知道 token）
auth.ts       token 存取 + 静默登录（MP: wx.login；H5: /auth/dev-token）
request.ts    编排：拼 Bearer、401 清登录态 → 静默重登 → 重放一次
modules/      record / recycle / search / dict / file / user
mock/         内存 stub（当前 USE_MOCK=false，保留作离线开发）
```

- 成功判定看响应体 `code`（200 成功），不看 HTTP 状态码；失败只用 `msg`（`utils/errorMessage.ts` 翻译可读文案）。
- 雪花 Long 主键一律 `string`，禁止当 number。
- 分页只经 `normalizePageQuery`；上拉只做 `if (hasNext) pageNum++`。
- 图片两段式：`presignImage`（走后端、带 Authorization）→ `uploadToMinio`（`uni.uploadFile` 直传 MinIO，**绝不带 Authorization**，formData 原样转发）→ 落库只存 `objectKey`。出站 `images` / `avatarUrl` 是后端现签 URL，会过期，**只展示不持久化**。

### 数据与页面状态

- **列表 / 详情 / 编辑器 / 搜索 / 回收站全部走正式接口**：`/record/*`、`/search`、`/recycle/*`、`/dict/{typeCode}`、`/user/profile`、`/file/*`。旧的 `/notes` 过渡层已删除。
- 删除 = 移入回收站（`DELETE /record/{id}`）；回收站页做恢复 / 彻底删除，并按 15 天保留期显示倒计时（后端定时清理尚未实现）。
- 标签显示名与颜色来自字典 `note_label`：唯一入口是 `utils/store/tags.ts` 的 `ensureTagDict()`，**只在 `App.vue` onLaunch 调用一次**，之后整个运行期只读响应式缓存；页面不要自己请求字典。
- 「我的」页资料是**本地存储 + 云端合并**：`utils/store/profile.ts` 负责清洗/校验/落盘（可离线首屏），登录态下 `GET /user/profile` 覆盖非空字段；保存先写本地，再 `PUT /user/profile`，云同步失败只提示降级。

### 渲染

- 详情页把正文交给 `utils/markdown/parseToSegments()` 分段：普通段 → `rich-text`，独占一行的图 → 原生 `<image>`，旧待办段 → `TodoList.vue`（`rich-text` 内部屏蔽事件，不能把待办放进去）。新编辑器不产生 Markdown，解析器主要为兼容旧数据与单测。
- `rich-text` 的样式必须写在**非 scoped** `<style>` 里，解析器输出的标签统一带 `md-` class 前缀（小程序不支持按标签选择器穿透）。
- 编辑器是纯文本 + 图片卡片 + 标签胶囊；正文 `textarea` 包在 `scroll-view` 里，点下方 `.blank` 收键盘，键盘高度写入 CSS 变量 `--kb`。细节见 `AGENTS.md` §3 与 `RUNNING.md` §八。

### 样式与主题

- 颜色/间距/字号只取 `styles/tokens.scss`（由 `vite.config.ts` 的 `additionalData` 注入每个 SCSS）与 `styles/global.scss` 的 CSS 变量。**不要硬编码色值**。
- 暗色模式：各页根 `<view class="page">` 绑 `theme-dark` class；原生导航栏/窗口/tabBar 由 `utils/store/theme.ts` 的 `applyChrome()` 在 `onShow` 下发。唯一允许硬编码色值的是 `chromeFor()`（原生 API 只吃真实色值）。
- 图标只用 `components/Icon.vue`（字体子集 + 码点映射），不要混入 emoji/文字符号；tabBar 图标必须是 `static/tabbar/` 下的 PNG。给 Icon 上色用 `color` prop——页面类选择器穿不进小程序自定义组件。

## 测试约定

- vitest 只跑 `tests/**/*.test.ts`，`environment: 'node'`，**不加载 uni-app 插件**。
- 因此可被单测的模块（`utils/markdown`、`utils/store/profile`、`tags`、`theme`、`listFilter`）在模块顶层**不能碰 `uni`**，且内部 import 用**相对路径**（vitest 不认 `@/` 别名）。
- 改解析器分段 / `checks` 累加、资料清洗校验、标签字典加载语义、主题色板时必须跑 `npm test`。
- 项目规则：日常不要主动跑最终构建/启动验证；涉及 `textarea` / `rich-text` / `input` 等原生组件的改动，最终仍需在微信开发者工具里实际点一遍，未真机验证的要如实标注。

## 已知缺口

- AI 生成报告（`/report`、Spring AI）后端未实现，前端未接入。
- 回收站 15 天保留期的后端定时清理任务尚未落地。
- 暗色模式 tabBar 图标仍是浅色系静态 PNG，深色下对比不足（图标资产待补）。
