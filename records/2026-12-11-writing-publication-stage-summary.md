# 从发表配置到纯内容仓库：写作工作流重构

研究日期：2026-12-11（北京时间）。由 ChatGPT（GPT-6.2）根据本轮对话、实际 Git 变更、CI 与 Cloudflare 构建和部署记录整理。研究者主动要求阶段总结。本文接续[上一阶段网站发布与写作工作流记录](2026-12-10--11-website-release-and-writing-workflow.md)，记录认识演进及实际结果，不将中途讨论的候选方案视为现行要求。

## 一、从减少字段到重新分配责任

上一阶段已经将原有复杂 Front Matter 减为 publish、date、slug 三项，并建立严格 Git Hook。Writing 的发布工具集中在隐藏的 .publishing/，Website 保存独立校验器，以免执行内容仓库中的程序。这些措施解决了当时的 YAML 格式化故障，却没有根本解除创作与发表的耦合。

研究者仍不满意文章发表体验，提出把写作相关配置集中到一份 TOML，交给 AI 维护分类定义、分类 slug、文章 slug 和日期，自己只负责写正文；进一步考虑彻底取消 Front Matter，并以分支表达发表边界。

初次检查确认 Writing main 有 18 篇文章，9 篇标记为发表。Website 内部仍重复定义具体写作分类：两处 Python 校验器及 TypeScript 分类索引均持有映射。分类的改变仍要求修改网站工程，这与内容与工程分离的目标不符。

这次改变并不是因为 TOML 比 YAML 更适合日常编辑，而是因为人根本不需要编辑发表元数据。TOML 留在 Writing，而不是移入 Website：发表配置仍属于内容，网站只读取和呈现。

## 二、分支讨论：保留同一份作品的连续性

研究者提出 main 中的文章全部正式发表，平时写作和提交不进入 main。关于仓库是否转为私有，最终保留公开仓库：草稿没有需要保密的内容，没必要新增构建凭证及管理成本。未发表不等于私密，历史与 dev 仍然公开。

AI 初期将原稿与正式内容理解成两套长期独立的快照，建议 TOML 只存在于发表侧，后来又提出只复制 TOML 回写作分支。研究者明确反对这种思路：希望绝大多数文章在 dev 和 main 中保持一致，方便 Git diff 比较；并指出软件工程中同一开发分支的两个功能先后合入主线、再同步主线修改，本来就是普通 Git 场景。

最终采用两个长期分支：

- dev 保存全部原稿、未发表文章与尚未发表的修改。
- main 仅保存正式发表文章、必要资源和统一元数据。
- AI 按研究者指定的范围，以 main 为基准引入 dev 中选定的文章及资源，整理元数据。获得确认后更新 main，再正常 merge 回 dev，保护仍在写作的内容。
- 临时 publish 分支或 PR 只在需要时使用，不是发表前提。不能机械合并整个 dev，也不能强制覆盖用户原稿。

通常两分支共享相同路径、正文及 TOML，仅有未发表的净变化，可用 git diff main dev 查看。重命名应同步元数据路径，尽可能保留原 slug；移动分类会改变网址，应告知研究者。撤回发表时必须特别注意正常合并可能将删除传播至 dev，需要保留原稿。若发表期间 dev 又修改了同一文件，则正常处理合并冲突，不承诺无冲突同步，也不另建同步程序。

## 三、发表入口的逐步取消

讨论初期，研究者设想私人管理端在发表前查看元数据与内容是否匹配。AI 一度将它扩展为写作管理：未发表变更列表、选择文章、候选审核、正式文章列表，以及管理端调用 AI 的方案。研究者明确选择由通用 AI 发起发表，而非引入专用 AI API，并指出 Reader 与本地编辑器已经具备成熟的阅读、比较与写作能力。

于是管理端先缩减为发表审核与预览，再讨论静态候选构建与实时 Markdown 渲染。研究者进一步否定预览的价值：普通 Markdown 在本地已经可以预览，没必要另建一套网站预览流程。AI 又提出只在管理端确认发表，并执行合并、同步和部署，甚至建议并入已有部署页面。研究者再次指出，AI 已经能直接操作 GitHub，为什么还要让网站负责合入 main 和同步 dev，徒增 API Key 与实现成本？

最后，研究者确认私人管理端不需要新增任何写作功能，现有前端保持原样。最终流程是正常写作并推送 dev，向 AI 指定待发表内容，AI 整理并展示变更及发表元数据，研究者通过对话、Reader 或 GitHub 确认，AI 完成 Git 操作；研究者在现有部署管理端触发公开站构建。

这段反复收缩很重要。AI 多次在已经存在可用工具的情况下，把低频工作流惯性地设计成新软件功能；研究者的连续纠正使问题回到实际需要。不是每项工作都必须在同一个界面闭环，更不需要为每次人工确认建设专门的状态、授权和服务。能由通用 AI 使用现成工具完成的低频操作，不应默认软件化。

## 四、最终内容契约

Writing 根目录只新增 publishing.toml 与简短 AGENTS.md；原有中文分类目录直接保留，不新设 content/。配置示意（仅为说明格式）：

```toml
version = 1

[categories]
"随笔" = "blog"
"个人经历" = "about"
"研究" = "research"

[articles."随笔/学思关系.md"]
slug = "learning-and-thinking"
date = 2026-12-11
```

示例并不表示《学思关系》已发表。真实配置见 [writing/main/publishing.toml](https://github.com/annouimo-web/writing/blob/main/publishing.toml)。

一级目录是分类，文件名是标题，正文来自 Markdown；分类和文章的 URL 标识由 TOML 保存，分类显示顺序取 TOML 定义顺序。不再重复保存 publish、title、category、id 等字段。研究者明确 date 是文章最近一次正式发表的日期：首次发表或修改正文后重新发表时更新，仅修改元数据、网站程序更新或重新部署不改变日期。历史文章迁移保留现有日期和 URL。

dev 不要求元数据完整，也不执行发布 Hook。main 中非隐藏分类目录内的正文 Markdown 均发表，根目录说明和隐藏文件不发表；实际文章与元数据、实际正式文章所属分类与分类定义必须双向一致，URL 合法且不冲突，必要的本地资源存在。检查集中在 Website 的受信任导入器内，不执行 Writing 中的代码，不另外维护发布脚本。Website 内部生成的 Astro Markdown 仍可有 Front Matter，这不是原稿格式要求。

## 五、实际实施：直接修改两个仓库

研究者明确无需 Codex 交接，由本轮 AI 直接完成，并要求顺便整理 Website 写作目录。迁移以 Writing [06b92ef](https://github.com/annouimo-web/writing/commit/06b92ef630c742944b1b647ac7bf8f74aa81bfbe) 与 Website [9dcab57](https://github.com/annouimo-web/website/commit/9dcab57e5ad5ee8cc9c9777331cc8aee52cbbcad) 为基线。

Writing 先读取 18 篇实际原稿，只剥离已有发表 Front Matter，不改写正文。迁移候选 [bf16cb5](https://github.com/annouimo-web/writing/commit/bf16cb5be10873d010ec115fa8ff9533b6de5889) 保留 9 篇已发表文章及其原有日期和 slug，删除 .publishing/ 及工具依赖，加入 TOML 和 AGENTS.md。从该候选创建 [77ac5b9](https://github.com/annouimo-web/writing/commit/77ac5b938abe255da506e8bb7f061f8bd068db06) 作为 dev，恢复另外 9 篇原稿，避免迁移中丢失草稿。研究者随后确认本地工作区已切换。

Website 的 [482d91a](https://github.com/annouimo-web/website/commit/482d91ad91bb0227030b44f8c2a2034b2676840d) 与 [96fcfcb](https://github.com/annouimo-web/website/commit/96fcfcbf664fbea7abdf5f62d176c8ae541df77f) 将原 writing/agents/ 的正式程序迁入 importer/，包括 import_writing.py、metadata.py、links.py 及必要测试；独立 generated/ 保存构建产物，不纳入 Git。使用 Python 标准库 tomllib，删除 PyYAML 及安装步骤；归档、导航、路由和 RSS 读取生成的分类及文章数据，不再在业务源码中指定分类。保留已有 Markdown、Obsidian 链接和资源转换。相应构建命令、CI、semantic.toml 和部署说明同步调整；不修改 Reader、陈列室、私人管理端及 Cloudflare 部署配置。

两仓库切换无法原子完成。先以临时验证分支固定 Writing 候选提交，运行 [PR #19 的完整检查](https://github.com/annouimo-web/website/actions/runs/48706322994) 和[预览](https://github.com/annouimo-web/website/actions/runs/48706299113)，均通过。临时来源配置只用于验证，不进入正式实现。研究者批准正式迁移后，Writing main 切换到 bf16cb5，Website main 切换到 96fcfcb，既有 Cloudflare 集成自动构建。

## 六、分类遗漏与失败测试：校验的方向比严格程度更重要

正式迁移过程中，研究者发现根本不存在“社会”文件夹，但 AI 沿用旧硬编码分类映射，在 TOML 中仍登记了 society。进一步追问为何发布前检查没有发现。检查源码确认：此前验证文章是否具备分类及元数据、文章元数据是否对应文件，却未反向检查分类定义是否对应实际发表内容。单元测试甚至把没有对应文章的分类视为正常数据。这不是单纯填写错误，也是契约与测试不完整。

Writing [4e53a95](https://github.com/annouimo-web/writing/commit/4e53a9504349393c1fc87954ce1db87163e18f72) 删除多余分类，随后以真实双亲合并提交 [f40089c](https://github.com/annouimo-web/writing/commit/f40089c5ebd14e6aedb3a5b128c9fe8f9c610951) 同步 dev，保留所有原稿。两个分支的 TOML 一致。

Website [8bd66cf](https://github.com/annouimo-web/website/commit/8bd66cf3bf5e2dd9681991a2ae85b9e3be625965) 补上实际正式文章一级目录与分类定义的双向检查，并加入缺失、多余分类的回归测试。[PR #20 第一次完整检查](https://github.com/annouimo-web/website/actions/runs/48707012636) 中，元数据测试、静态构建、文章路由和 RSS 都通过，但浏览器回归失败：scripts/agents/gallery-preview.test.mjs 仍硬编码四个分类，包括已删除的社会，并固定点击随笔。

正确的修复不是将四个分类改成三个，而是让浏览器测试从本次生成的 categories.json 读取名称、顺序和 slug，动态检查导航及分类页面，保留有文章时的正文阅读验证。[8fc8686](https://github.com/annouimo-web/website/commit/8fc868672eda95431c5bdad8777f063d5e61dda4) 完成修复。研究者确认新一轮 CI 通过，AI 再核对结果后将已验证提交快进合入 dev 和 main。

这一过程说明，精简不是少做必要检查，而是避免重复权威来源及无关约束。尤其不能将一次旧数据上通过的测试理解为新机制已验证充分；业务代码去除硬编码之后，测试也应针对可变契约，而非继续保留旧配置的假设。正式迁移的初版已经进入生产后才发现遗漏，不能将这段过程描述成首次上线即完全无误。

## 七、最终状态与实际验证

| 仓库 | 分支 | 提交 | 结果 |
| --- | --- | --- | --- |
| Writing | main | 4e53a95 | 9 篇正式文章、3 个分类 |
| Writing | dev | f40089c | 18 篇原稿，与 main 共享文件完全一致，仅多 9 篇草稿 |
| Website | main = dev | 8fc8686 | TOML 导入及校验修复已合入 |
| 组织 .github | main | 8d1927d（本文入库前） | 架构总纲同步现行设计 |

最终 [Release Check](https://github.com/annouimo-web/website/actions/runs/48707410350) 和[预览](https://github.com/annouimo-web/website/actions/runs/48707404847) 均成功；[PR #20](https://github.com/annouimo-web/website/pull/20) 已合入，验证用 PR #19 已关闭。

Cloudflare 正式构建 50f1f608-9b4b-4410-bb64-0bb461417a7c 于北京时间 12 月 11 日 11:43:56 成功。实际构建日志确认从 Writing 4e53a9504349393c1fc87954ce1db87163e18f72 导入 9 篇文章、0 张图片，生成原有 9 个文章路由、blog/about/research 三个分类页面及 /writing/index.xml，没有生成 society。Worker 部署记录确认版本 39b30fbc-46fe-48a4-bda4-419de9de7b4c 承担 100% 生产流量。构建仍有少量 LaTeX 格式警告和 Vite 警告，未阻止发布；本轮没有直接逐页访问正式网站验证实际视觉效果，不把构建成功等同于浏览器验收。

最后核查时，Writing 的 migration/publishing-toml、Website 的 feature/writing-toml 与 feature/writing-toml-check 仍为临时分支，当前 GitHub 连接器没有删除分支能力，需研究者按需清理；PR #20 对应分支已自动删除。无需为这次迁移长期保留锁定或兼容程序。

## 八、回归日常创作

研究者询问 dev 的提交消息格式，认为 feat/chore/refactor 不适合内容仓库。AI 建议不机械套用 Conventional Commits，以文章为中心用自然中文描述创作进展，例如“学思关系：完成初稿”“为什么我们需要导数：整理文章提纲”；多篇一起修改时可以写“整理近期随笔”，无须详细总结时“写作进展”也足够。main 中的 AI 发表提交可以写“发表《文章名》”“更新《文章名》”。这只是建议，不入库成为强制规范，更不设置 Hook。

本阶段以真实部署成功为停止点。后续首先正常写作，在真实发表任务中检验分支同步、元数据维护及现有手动部署体验，再按需修正问题。暂不建设发表预览、专用 AI 服务、写作后台、独立校验工具或自动发布系统。

此次最重要的认识不是换用了 TOML 或两个 Git 分支，而是重新确定了复杂度的归属：创作者不应承担网站发表所需的元数据与工具操作；AI 能够直接完成低频 Git 工作；Website 专注于读取和呈现已经确认的内容。已有工具能满足需求，就不再建设新的机制。