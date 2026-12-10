# 博客自动发布：内容边界、部署权限与公开性

研究阶段：2026 年 11 月 14 日。此时博客仍为独立 Hugo 工程，尚不是后来统一网站的实现。本记录聚焦本次对话实际讨论的发布机制，不将后来的架构总纲倒写为当时的认识。

## 从写作到公开网站

此前形成的方案是将 Obsidian 写作与 Hugo 工程分离：日常写作通过 iCloud 同步，使用 Git 提交写作仓库；发布由写作仓库的 GitHub Actions 触发，读取独立的私有 Hugo 仓库，筛选明确标记 `publish: true` 且不是草稿的文章，转换内容、构建 Hugo，再通过 Wrangler 部署到 Cloudflare Workers Static Assets。

这一阶段的主要目标是减少日常发布操作，同时保持私人写作与公开内容的边界。发布不是把整个写作目录复制到网站：文章需要合法 slug 等元数据，图片按引用选择，转换失败时停止部署。写作侧的 pre-commit 检查用于提前发现 slug 问题。旧的本地同步机制仍有遗留，并未在本次对话中全面清理。

跨仓库读取使用 `BLOG_REPO_TOKEN`（仅需博客仓库内容读取权限），部署使用 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`。密钥放在写作仓库的 Repository secrets 中，而不是提交到源码。

## 权限选择：从账户级到单 Worker

助手最初建议使用账户级 Workers Scripts Edit，并认为不需要 DNS、Pages 等额外权限。用户实际配置时发现该权限标为旧版，且新版允许选择指定 Worker，询问 Metadata Read-only、Content Read-only、Editor、Admin 中应该选择哪一项。

经查询 Cloudflare 官方权限文档，确认已有 Worker 的部署可以使用该 Worker 的 Editor 权限；创建 Worker 则需要产品级 Admin，变更域名或路由还涉及其他权限。由此修正原建议，选择 Individual Workers / Specified Workers，仅授权 annouimo-blog 的 Editor，不为一次内容部署授予整个账户的 Worker 编辑权限。

参考：[Workers roles and permissions](https://developers.cloudflare.com/workers/authorization/workers/)。

## 首次运行失败与验证

用户配置密钥后手动运行 Actions，结果失败。助手起初无法直接列出所需运行记录，请用户提供运行链接后读取任务日志。

[失败运行](https://github.com/Annouimo/Annouimo-writing/actions/runs/43550062963) 显示两个仓库检出、Python 环境和依赖安装均成功，失败发生在 Prepare publishable content，尚未进入 Hugo 构建或 Cloudflare 部署。因此不能把失败归因于部署权限，也不能据此证明部署权限已通过验证。

实际原因是助手此前修改 cloud_publish.py 时把换行写成了字面量反斜杠 n，导致 Python SyntaxError。助手修复该错误，并在工作流中增加 compileall 语法检查。用户随后确认运行成功。此次故障表明，至少应先检查脚本语法，并以实际运行日志区分代码、构建与权限问题；当时并未建立完整的自动化测试体系。

相关提交：[脚本修复](https://github.com/Annouimo/annouimo-blog/commit/cf8961da60e1099342050a516e337e1dcb1aafe2)、[语法检查](https://github.com/Annouimo/Annouimo-writing/commit/2712a6708558138fa5a760159f2f3dcd88a56218)。

## 公开页面应反映实际内容

发布成功后，用户提出三个小调整：

- 没有可发布文章的文件夹不应显示在公开页面中。原实现为所有配置栏目生成首页及菜单，即使栏目为空。修改为依据实际发布文章确定活跃栏目，清理旧生成栏目，仅为活跃栏目生成首页、导航及 mainSections。配置中的栏目映射仍保留，未来有内容时可以重新出现。
- 归档入口存在但访问返回 404。原因是发布工程没有对应的归档内容页；修改为构建时生成 PaperMod archives 布局所需页面。
- 新建的 why-notes Worker（learn.annouimo.com）应加入博客导航，放在陈列室右侧。助手采用“学习笔记”作为菜单名称，用户未进一步确认命名。此时采用独立站点之间的导航连接，并未进行前端整合。

上述修改已提交至博客仓库；本次对话未记录修改后的线上验收结果。由于当时工作流由写作仓库触发，博客工程本身的修改需要再手动触发发布才能验证。

## 博客工程是否有必要公开

用户在上述改动后询问能否、以及是否有必要公开 Annouimo-blog。助手区分了网站工程和私人写作资料：工程公开不必伴随写作仓库公开；Cloudflare 与 GitHub Actions 并不要求源码公开。公开工程可能有利于他人参考实现、展示维护过程和接受反馈，但对网站运行本身没有明显收益。

助手建议暂时保持私有，待发布稳定后审查当前文件与 Git 历史中的私人文章、路径、联系方式、密钥及工作流日志，再决定是否公开；仅删除当前文件中的敏感内容不足以清理历史。此处只是建议，并未实际完成历史审计，也未记录用户对公开性的最终决定。

## 阶段边界

此阶段的成果是独立博客的自动发布链路及其内容筛选、导航和权限调整。它不等于整个个人网站的最终架构。独立 Hugo 工程、独立讲义站和陈列室之间的链接，是当时的实现形态；后续是否整合、如何共享设计、如何重新组织发布机制，应在相应研究阶段记录。本次对话没有实质讨论品牌价值定位或视觉方案，不补写相关结论。
