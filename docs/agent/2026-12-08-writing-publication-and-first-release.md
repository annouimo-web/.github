# 从写作内容导入到首次正式上线

研究时间：2026 年 12 月 8 日。承接 [公共设计与写作页面](2026-12-08-website-design-and-writing.md)。记录内容发布、分支与管理端边界如何逐步确定，以及第一次生产部署的实际验证与遗留问题。

## 发布方式：研究者提出手动触发

写作页面获得认可后，研究者提出：未来在 Cloudflare Access 保护的管理员子域名中增加手动发布按钮，每次正式构建直接拉取 writing 源码，分类沿用文件夹，writing 仓库中非内容部分因此可以简化。

这意味着日常保存与网站发布可以分离。助手检查当时 writing/main，发现它已经是公开仓库，保存中文目录中的 Markdown、Git Hook、slug 检查脚本，以及历史 Hugo 工作流和旧 Astro 自动发布工作流。建议把导入、验证和发布归入 website，保留 `publish: true` 且非草稿的发布范围、现有标题与日期等中文元数据和 slug。仓库公开与网站发表是两件事；研究者明确认可 writing 继续公开，本地 Hook 暂保留。

助手最初倾向管理员 Worker 通过 GitHub API 触发 Actions，因为已有 Actions 预览基础、跨仓库 checkout 灵活。研究者反而偏向 Cloudflare 直接触发：公开 writing 无需读取凭据，避免 GitHub Token、Cloudflare 部署 Token 等跨平台权限配置，而且 website/main 更新也应自动部署。于是比较方案后改用 Workers Builds，而非让 Actions 承担生产发布。

原理：Cloudflare 官方 GitHub 集成接收 main 推送事件，临时构建环境拉取 website 源码，执行 Git、Node、Python 等构建命令；其中额外 clone 公开 writing/main，生成静态 HTML、RSS 与资源，再部署 Workers Static Assets。日常访问无需实时读取 GitHub 或解析 Markdown。未来管理员 Worker 只需向特定分支的 Deploy Hook URL 发 POST；该 URL 本身是凭据，必须保存在服务端 Secret，不能进入前端。Access 保护页面与 API，仍需校验身份、请求来源及处理错误。提交构建请求成功不等于发布成功；初版不为进度展示预建数据库或队列，可用 Cloudflare 自带记录，必要时再接只读 Builds API。

两个触发方式共存：website/main 更新自动触发，管理员按钮手动触发；writing 提交本身不触发。但任意一次构建都会读到 writing 最新 main 中显式允许公开的文章，因此合入 website/main 也会同时发布最新文章。不人工维护 writing 锁文件，每次构建自动记录真实使用的两个 Git SHA。此时研究者强调仍在早期，以上是计划，不立即接入 Cloudflare。

## 开发分支与管理端样式共享

研究者提出只在重要进展时合入 main，日常工作先进入 dev；同时质疑 admin 独立仓库如何共享样式。助手比较三个方案：

- 独立 admin 与 design 仓库：边界清晰，但重新引入组件包、跨仓库版本协调和发布成本。
- 同一仓库的独立应用：直接共享源码、独立构建与部署，兼顾公开站的静态需求及管理端的动态操作和安全边界。
- 同一应用：当前目录最简单，但可能把公开站和私人管理逻辑、认证及部署混合。

研究者认可第二种方向。未来倾向在 website 内形成多应用工程，公共主题、标识、基础控件直接共享，管理端和公开端独立 Worker，Access 保护管理端。框架不必相同；文章阅读布局等栏目专有部分不强行共享。实际建设 admin 时再搬移需要跨应用复用的代码，不提前建立空目录、Monorepo 工具或设计包。

分支方案逐步收敛为 main（稳定重要成果）、dev（日常集成与 GitHub Pages 预览）及按需短期分支。后来在首次上线讨论中进一步明确：小修改直接提交 dev；独立较大功能、迁移或实验用 feature/*、fix/*、experiment/* 等，从 dev 创建、通过 PR 合入 dev。AI 在已授权范围完成必要验证及日常合并；人审核重要产品决策，dev 合 main 必须获明确批准。功能分支不默认部署，有体验需要才提供临时预览。Git 的引用命名不允许 dev 与 dev/xxx 同时存在，实际迁移遇到了这一限制。

## 第一次落实：分支、真实内容与旧发布退役

研究者审核实施计划后，明确修正助手原先保留旧博客自动发布的建议：旧发布机制可以直接删掉，旧站只是不能再更新。于是：

- 原 dev/writing 与长期 dev 冲突，先创建 transition/dev、将已认可的 [PR #4](https://github.com/annouimo-web/website/pull/4) 改目标并普通合并，待短期分支自动删除再建立 dev；[PR #5](https://github.com/annouimo-web/website/pull/5) 将真实内容导入与预览流程合入 dev。website/main 当时未动。
- writing/main 提交 [5d10c6f](https://github.com/annouimo-web/writing/commit/5d10c6f9683e478b6b89e5f27148c731850b712c) 删除两套旧发布工作流、精简 PUBLISHING.md，保留 Git Hook、检查脚本、原稿和公开性，不改变旧站已部署内容。
- 复用 legacy-publishing 的 Python 导入和 Obsidian 链接转换能力，放在 website 的写作模块内；按四个顶层目录确定分类，明确公开且非草稿才导入，校验 slug、日期、链接及引用资源，生成内容不提交到 website。构建前自动获取 writing/main；预览和正式环境分别使用正确的 URL 前缀。保留标题/副标题，恢复静态 RSS，自动生成 build-info.json 记录实际 website、writing SHA、文章与图片数量、时间。删除六篇模拟文章。
- 组织总纲与协作约定在 [.github 提交 c4cb7e2](https://github.com/annouimo-web/.github/commit/c4cb7e2dfd69fb685132457f7364fafed7b05130) 中落实长期分支、内容来源和未来发布/管理端方案。当时仍明确未配置生产。

切换 dev 后 GitHub Pages Job 在启动前失败，无可用日志。助手拆分构建与受保护的部署环境任务，确认真正的内容构建成功：[工作流 48033775535](https://github.com/annouimo-web/website/actions/runs/48033775535) 导入 9 篇文章（个人经历 3、社会 3、随笔 2、研究 1），未导入 7 篇未明确公开的文章；无本地图片，检查 9 篇路由与 RSS 一致。部署仍受阻，推测是 github-pages 环境分支限制，精确原因未通过 API 核实。研究者随后完成 GitHub Actions 设置并确认成功，工作流最终也显示成功。这个过程区分了构建成功与部署成功。

## 第二次落实：提前替换主页并正式上线

研究者认为已经具备上线条件，可以先部署 Cloudflare，不必等全部栏目迁移完成。助手原建议先恢复旧软件项目列表、研究保留占位、陈列室导向旧站，创建新 Worker，旧站暂作回退。研究者简化要求：软件、研究直接进入占位页即可；陈列室跳转旧站；修改完成直接合入 main，由本人配置 Cloudflare。

[PR #6](https://github.com/annouimo-web/website/pull/6) 在 dev 将陈列室入口改为 `https://gallery.annouimo.com/` 直接外链，取消新站陈列室占位路由，软件和研究仍是占位页。新增 `npm run build:cloudflare`（安装 Python 依赖、拉取 writing 并 Astro build）和 `npm run deploy:cloudflare`（`npx --yes cf@latest deploy ./dist`），保持 assets-only 静态部署，不引入 SSR 或 Worker 运行时代码。Cloudflare 配置说明在 [website/docs/deployment.md](https://github.com/annouimo-web/website/blob/main/docs/deployment.md)。

[上线前验证](https://github.com/annouimo-web/website/actions/runs/48039946908) 同时检查正式根路径、主页四项链接、9 篇文章与 RSS、设计预览排除以及 GitHub Pages 构建部署，均成功；一次性的生产检查步骤随后移除，不长期重复构建。按研究者授权普通合并 main，GitHub 自动删除 dev 后重建，最终两个长期分支同步于 `70c632f130c0a42744ac26bba0f57b4485229493`。[最终 dev 预览](https://github.com/annouimo-web/website/actions/runs/48040161278) 成功；此前一次只移除临时检查的预览被新运行取消。未来可考虑保护 dev 不被自动删除，尚未设置。

研究者自行完成 Cloudflare 创建、GitHub 集成与正式域名切换。助手只读检查，未修改 Cloudflare 配置：

- Workers Builds 连接 annouimo-web/website，触发范围仅 main，根目录 /，使用上述两条命令，构建缓存启用。首次由手动触发，记录为成功；尚未通过真实下一次 main 推送验证自动触发。
- 2026-12-08 10:36 UTC 左右完成生产部署，首次构建约 60 秒，9 篇正式文章、17 个静态页面/路由、99 个静态资源，实际 writing 版本为 5d10c6f。最新生产部署记录显示单一版本承接 100% 流量。日志中部署目标原名 website；域名第一次读取也是 website，随后查询改为 annouimo-website。本次归档前重新读取，www 最终明确绑定 annouimo-website，Worker 列表也只有该新站名；不推断名称变化的具体操作。workers.dev 与预览 URL 在上次检查时均关闭。
- blog.annouimo.com 仍为 annouimo-blog，gallery.annouimo.com 仍为 media-tracker，demo.annouimo.com 仍为 demo。最初建议保留 annouimo-home 作为回退，但最终 Worker 列表已不含它；不能假定旧 Worker 仍可直接恢复绑定。
- Cloudflare 日志中 Python 实际为 3.14（PyYAML 现场编译），Node 为 24；构建成功。有少量 KaTeX 兼容性警告（数学环境换行与中文标点），npm 报告 4 项低严重度漏洞。不修改原稿或盲目升级。当前没有本地图片，图片转换尚无真实样本验证。

## 当前状态与下一对话

正式站点：[www.annouimo.com](https://www.annouimo.com/)、[写作](https://www.annouimo.com/writing/)、[RSS](https://www.annouimo.com/writing/index.xml)、[构建版本](https://www.annouimo.com/build-info.json)。开发预览：[GitHub Pages](https://annouimo-web.github.io/website/)。研究者报告迁移已完成，Cloudflare API 与日志支持域名绑定、构建和部署已成功；助手未能独立访问正式网页，未核实实际 HTTP 响应、根域名跳转、视觉效果及线上 build-info 中的 website SHA，不能用部署成功替代浏览器验收。

组织总纲中的“尚未正式接管”等阶段描述仍是上线前状态；需要在后续按实际情况更新。本记录仅补充历史过程，不改写前阶段记录或未获进一步授权的正式规范。admin 与 Deploy Hook 手动按钮尚未实施。软件、研究暂占位，陈列室继续旧站业务与数据；旧博客不再自动更新。下一阶段助手建议优先讨论陈列室迁移，因为公开展示、API、已有数据库和私人管理端的边界会影响 admin 的具体实现。研究者准备开启新对话；尚未在本轮批准陈列室的具体实施方案，应先阅读 legacy-gallery 的 main 与开发分支和现有业务约束，不直接照搬或重建数据。
