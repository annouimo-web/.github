# 旧工程审计：从三个站点到统一公开应用

研究阶段：2026 年 11 月 26 日。承接[仓库组织讨论](2026-11-26-website-repository-organization.md)。本次主要是静态审计与架构讨论，未实施代码合并或部署切换。

## 审计事实与局限

读取三个旧应用默认分支的 Git 文件树：legacy-home 13 个文件、legacy-publishing 30 个、legacy-gallery 94 个（包括文档、配置、资源等）；Writing 23 个、Notes 42 个、legacy-blog 150 个。规模不构成使用大型 Monorepo 框架的理由。

Home 主要是一个 Hugo 页面模板、链接列表模板和 CSS，可低成本改写成 Astro。需要注意，博客真正使用的共享设计资源在 Home 的 shared-design 分支，而不是 main。design.lock 指向当时 shared-design 的提交 dc1d3fcd；包含 tokens.css、navigation.css、sites.json 及图标。不能只合并 main 就认为设计已完整迁入。

Publishing 已有文章、归档、RSS、MDX 讲义和布局实现。原有文章导入（Python / PyYAML）、Obsidian 链接转换、callout 渲染有实际价值；讲义导入脚本从 notes.lock 对应提交复制内容、组件及几个固定的 lib 文件，设计同步脚本从 design.lock 下载共享资源。后一种跨仓库设计同步在统一工程后可删除。手写 deploy-preview.mjs 实现资产哈希、上传和预览部署，固定 Worker / Preview 标识，引用未在 package.json 直接声明的 blake3-wasm；助手建议原生预览方案验证后淘汰它，而不是继续维护上传协议。

Gallery 具有 Vue Router、公开和后台布局、Hono public/admin 路由、Zod 校验、业务状态与数据库查询/写入分层、SQL 迁移及 CI 测试。访问控制中间件验证 Cloudflare Access JWT 的签名、issuer、audience，缺少配置时拒绝管理 API；写操作要求同源 Origin。配置中有独立生产/预览 D1，注释却仍写成共用数据库，属于需要纠正的历史遗留。安全边界与原有数据模型值得保留。

另外检查了各仓库分支：Home shared-design 必须考虑；Gallery dev 落后 main 一个提交、无独有提交，shared-design 则领先 main 六个提交，包含公共导航和页面改动。还存在 Gallery 后台工作流、Publishing 知乎导出实验及导数讲义预览、Notes 导数讲义草稿、Writing 学习方法草稿等分支。部分含斜杠分支的差异查询失败，未完成审查。不能据此宣称所有分支均已合并或可删除。

legacy-blog 的 Wrangler 配置仍指向现用 annouimo-blog Worker，误运行旧部署可能覆盖当前生产站；应确认连接已关闭后归档，而非将旧 Hugo 博客并入新工程。

## 内容边界与发布职责

早期文章筛选、内容归属、发布权限和原生预览的具体形成过程，见[11 月 14 日记录](2026-11-14-blog-publishing.md)及[11 月 23 日记录](2026-11-23-blog-content-and-deployment.md)，此处不再复述。审计确认 Writing 仍直接部署博客，Notes 独立站已退役但仍保留部署命令，文章筛选也不是公开 GitHub 仓库的保密措施。

这次统一工程讨论延续将发布职责收归网站、内容仓库仅检查并通过 Deploy Hook 触发构建的方向，但进一步将发布主体从 Publishing 改为 website，考虑同一仓库按目录触发三个 Worker。助手此时仍建议保留 notes.lock，以明确讲义经审阅的版本，并记录 Website、Writing、Notes 的实际 SHA。此建议尚未成为最终的版本策略，未实施或验收。

## 第一轮技术方案：保留三个应用

助手在审计后仍主张 apps/home、apps/blog、apps/gallery 三个应用并存，公共设计放工程内。建议 Home 迁入 Astro；Gallery 现有 Vue SPA 暂时保留，理由是避免路由、数据和权限回归；统一 Node.js 24、npm Workspaces、TypeScript，但不为统一而重写 Python 导入器或立即升级 Gallery 的 Bun/TS 依赖。不引入大型 Monorepo 工具，不改数据库。视觉设计先复用 CSS 变量、排版、图标、导航数据，组件只在有真实复用需要时抽取。此时还拟保留三个既有 Worker、旧域名和 URL，先预览后切换生产。

## 用户质疑：统一代码仓库并不等于统一网站

用户不同意将 Gallery 整体保留为现有的重型应用，指出公开页面的核心只是展示，不需要完整 SPA；应把公开展示迁入 Astro，部分功能改为组件，与其他公开页面真正统一。私人管理后台可保留。用户进一步提出是否可以将后台前端也移到 website，而 Gallery 只提供后端，以明确前后端分离、便利未来维护。

助手因此重新读取公开页面、路由和 API。两个核心公开业务入口是 GET /api/public/categories/:slug 和 GET /api/public/works/:id。PublicHome 当前负责请求分类数据、按年份归档、在读进度及搜索；PublicWork 请求详情和历史并显示进度图。两者依赖 Vue Router 和客户端请求，但核心功能多数是展示与少量交互。后端已提供独立的 public/admin 路由，公开查询有 ETag 与缓存控制，管理端接口另做鉴权、同源校验和输入验证。说明公开前端不必与后台应用绑定，也不必重做数据库业务逻辑。

这使此前把「避免改动」等同于「保留整个 Gallery 前端」的理由不再充分。保留有效的业务规则和数据，不意味着保留旧的展示架构。

## 修正后的方案比较与尚未决事项

助手比较了三种结构：

- A：公开页迁入统一 Astro，Vue 管理后台和 Hono API 继续作为旧式组合维护。变更较小，但后端仍和后台部署绑定。
- B：Astro 公开站与 Vue 私人管理前端统一放入 website，Hono 作为独立服务，代码层分离、部署可独立，接口类型共享。助手此时倾向将后端也放入同一 Monorepo，避免新跨仓库耦合；这是建议，不是用户已确认的仓库边界。
- C：把公开页面、后台和 API 全部迁进 Astro 全栈工程。部署集中，但增加后台及业务逻辑改造成本。

B 的拟议目录是 apps/public、apps/admin、services/gallery、packages/design、packages/gallery-contracts。公开站统一布局、导航和组件；后台按操作任务保留独立布局；后端承担查询、权限、业务写入及数据库。未来后台可扩展其他个人管理功能，但尚无必要为其提前建设通用平台。

由于阅读进度会在管理后台更新，助手当时提出首页、博客、讲义 SSG，Gallery 分类和作品详情 SSR，搜索和图表作为按需加载的交互组件，避免每次更新重新构建网站。**这是历史候选方案，并非最终确定的渲染策略。** 此次对话尚未讨论删除独立公开作品详情页或全站静态化，也未评估只在静态页面客户端按需读取 API 是否更简单。静态优先及取消详情页的后续认识见[11 月 28 日产品与品牌研究](2026-11-28-website-product-and-brand.md)，不在此重新论证。

部署方面，助手设想 Public Worker 和 Admin Worker 通过 Cloudflare Service Bindings 调用不公开域名的 Gallery Backend，只有后端持有 D1 binding。后台可经同源代理请求 API，但服务绑定不会自动解决 Access JWT 转发、请求来源校验、公开与管理接口授权，预览绑定也需隔离到预览后端和预览 D1。没有实际验证这些设计。统一域名（www 下的 /blog、/notes、/gallery，admin 子域名）也被提出；助手初始曾要求保持旧 URL、此时承认域名与工程统一是独立决策，旧链接与 RSS 迁移成本需考虑。用户没有在本次对话中作最终选择。

## 阶段性认识与验证边界

用户明确希望的是统一的 Web 工程，以及公开展示和私人管理的职责分离；助手对具体 Monorepo 边界、SSR、Service Bindings、Worker 数量、URL 保留提出了不同阶段的候选方案，不能一并视为共识。此处认识转折是从「把三个站点放在同一个仓库」转向「公开网站作为一个整体，后台与数据服务按职责划分」。

迁移期间应避免两套发布机制争夺生产 Worker、预览触及生产数据、管理 API 未授权访问、草稿意外进入生产、遗漏未合并成果。助手提出先记录基线、核对分支和内容来源、利用旧工程成果、验证预览后再切换和归档；未要求复刻所有旧功能。审计未运行构建及测试，未确认线上域名、Access 策略和实际部署状态，亦未实施任何代码修改。后续对仓库边界、静态优先、内容版本及域名的修正，见[11 月 28 日工程架构研究](2026-11-28-website-architecture.md)。视觉与价值定位的后续讨论另有记录范围；本阶段不补写未发生的品牌决策。
