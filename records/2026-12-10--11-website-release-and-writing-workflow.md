# 从网站正式发布到写作工作流的收敛

研究日期：2026-12-10 至 12-11（北京时间）。由 ChatGPT（GPT-6.2）根据本轮对话及可恢复的分支讨论、用户反馈、实际 Git 提交、PR、自动检查和 Cloudflare 构建记录整理。研究者在网站发布和仓库清理后主动触发阶段总结。本文记录研究历程，不代替现行设计或协作约定。

本对话曾在过程中开出分支，前半段的认识已经分别记录在[语义文件树与工作流](2026-12-10-semantic-tree-and-workflow.md)、[Reader 阶段建设总结](2026-12-10-reader-stage-summary.md)、[协作约定与记录归属](2026-12-10-collaboration-and-records-consolidation.md)及[从工程认知到日常使用：Reader 完善与统一网站发布准备](2026-12-10-website-release-preparation-stage-summary.md)。这些记录已入库，不重复撰写。后续 Markdown、Reader 工程操作等讨论曾在对话内形成候选阶段总结，但截至本次整理未发现相应独立入库记录；本文从上次正式发布准备的结束处接续。部分较早分支的原始逐轮对话未能完整恢复，涉及这些内容时以能够核实的决策、源码和提交为依据，不补造讨论细节。

## 一、完成统一网站的阶段发布，再以实际使用发现问题

上一轮 Website 已完成 Reader、陈列室、公共设计及部署管理的集成准备，但最新候选的完整检查曾因软件入口修改后 Reader 浏览器测试定位失败而中断。后续集成候选 [PR #13](https://github.com/annouimo-web/website/pull/13) 的[正式发布检查](https://github.com/annouimo-web/website/actions/runs/48552487991)通过，于 12 月 10 日 22:24 合入 main（[7ac225b](https://github.com/annouimo-web/website/commit/7ac225b6346e01cb8f5fe237b6b929c79fe185b2)）。之前关于凭证、缓存、语义文件树、真实预览与协作边界的研究至此进入实际使用阶段，不再从头设计。

真正使用管理端的网站部署入口时暴露出运行环境差异：先前的测试并未完全反映 Cloudflare Workers 中的请求行为。旧兼容设置不支持 redirect: 'error'，而管理端获取同一 Cloudflare zone 中公开站版本信息也需要正确经过公开站路由。修复采用 redirect: 'manual' 并拒绝非成功状态，仍不跟随重定向；管理 Worker 增加 global_fetch_strictly_public 兼容标志。补充实际 Workers 运行时的测试，而非仅依赖模拟 fetch（[543da20](https://github.com/annouimo-web/website/commit/543da208cadda06218aa5cd170ff58e87844e776)）。没有因此改变 Secret 的归属、Access 授权或部署目标。

经 [PR #16](https://github.com/annouimo-web/website/pull/16) 合并后，研究者在正式管理端实际确认手动部署能够成功。手动部署从纸面设计和模拟预览成为真实可用的操作。这里仍区分请求接受与实际构建成功，不能只用按钮提示代替 Cloudflare 构建记录。

## 二、阅读体验、Reader 的真实入口与工程操作

发布之后继续解决实际体验中出现的遗漏。写作归档补充 RSS 入口；陈列室首页与维护界面继续精简布局，低频维护不应挤占日常操作的主要位置。相关调整集中在 [024d82f](https://github.com/annouimo-web/website/commit/024d82fb9a89bfe3d2848a8ecc08ff15da2a3244)、[87b8802](https://github.com/annouimo-web/website/commit/87b880291ab51036fb1063877e81a1e60f9d585c)。这里记录本轮已落实的调整，不重新复述上一阶段已经总结的陈列室设计。

Reader 的阅读入口继续从使用目的而非内部数据结构出发调整。统一关注流程、明确来源选择并按来源分组；已有仓库和关注对象不必通过重复的操作路径打开。Reader 可以接受 GitHub 的仓库、目录和文件链接；正文中的相关 GitHub 链接可在新标签页打开 Reader，使阅读入口更自然。关注与阅读仍是不同的动作，不把关注当成阅读的前提。

研究者还希望在阅读仓库时直接了解工程状态。Actions 和 Pages 属于工程使用中的实际需求，但不宜重新建设一个完整的 GitHub 管理后台。Reader Core 增加按需读取公开仓库 Actions 及 Pages 状态的能力（[d414516](https://github.com/annouimo-web/reader/commit/d4145169d4f3d71bb8e7f43f350732ba553a5bc3)），Website 接入链接阅读和仓库状态（[5c75b7e](https://github.com/annouimo-web/website/commit/5c75b7edc54b0fc23124f391da4188c3f4929d0f)），并补充统一关注、来源选择及链接与状态的回归验证。Reader Core 正式合入 [a007ce0](https://github.com/annouimo-web/reader/commit/a007ce05e4764a1738ea689f715ee7b1d5c460bf)，Website 运行依赖固定于功能提交 d414516。仍遵守公开仓库、按需读取和 API 限流的原有边界。

上述调整与部署修复经 [PR #16](https://github.com/annouimo-web/website/pull/16) 进入生产 main（[e574a58](https://github.com/annouimo-web/website/commit/e574a5877ce1f6d67298239f8719f493d5500b65)）。此时 Markdown 标题的配色仍存在进一步调整的空间。

随后研究者对 Markdown 层级表达继续提出意见。标题不应依赖强调色和自动分割线来体现章节关系。早期调整仍曾给 H2 使用强调色；最终参考 Kami，所有标题统一采用正文色、500 字重，通过字号、行高及上下空间区分层级。H1、H2、H3、H4 依次采用 2.125、1.65、1.35、1.125rem，H5/H6 为 1rem；扩大章节之间的空间并收紧相邻标题之间的间距，不为 H2 自动生成分割线。公共 Markdown 样式集中维护，而非为 Writing 和 Reader 另写不同的标题体系（[57885fe](https://github.com/annouimo-web/website/commit/57885fefcde3d969681c65739fed778244e6f)）。这种处理表达的是正文自身的结构，而非将每一章设计成独立界面模块。

工程状态入口起初在更多菜单，实际使用后发现频率较高，因而提升至顶栏；刷新分支列表进入分支选择器，不再与其他版本动作混杂。Actions 由最近运行的平铺列表改为按工作流聚合，各工作流展示最近一次运行，历史按需展开；Pages 提供直接入口。仅在状态对话框打开且存在运行中的工作流时每 60 秒刷新，不在整个 Reader 会话中持续轮询，也不承诺最近读取的状态是实时的。AI 曾尝试让顶栏图标反映工程状态，研究者最终明确取消动态变化，维持一个稳定的入口图标。实现及测试见 [fd2d98d](https://github.com/annouimo-web/website/commit/fd2d98d089cb495180dd1504a6219b8288ad7807)、[4e60559](https://github.com/annouimo-web/website/commit/4e60559da03dc1fa8abfbbdfda0f3e63de156de6)、[450c16d](https://github.com/annouimo-web/website/commit/450c16d264a88dd354d70e460b586e45e10a1617)。

研究者批准发布，候选[预览](https://github.com/annouimo-web/website/actions/runs/48677110404)及[完整发布检查](https://github.com/annouimo-web/website/actions/runs/48677120770)通过后，[PR #17](https://github.com/annouimo-web/website/pull/17) 合入 main（[58f0e0d](https://github.com/annouimo-web/website/commit/58f0e0d4975eb4c7650d586bac6ce587fbd95c38)）。Reader 的工程状态仍只是阅读时获得工程信息的辅助能力，不能用动态图标代替实际判断，也不因此增加生产控制功能。

## 三、一次写作发布故障引发的工作流反思

12 月 11 日早晨，公开站在上述正式发布中构建失败，管理端正常部署。此前的 Website 候选检查通过，而生产构建重新拉取 Writing main 时读到了新的文章内容。研究者日常写作已经由 Obsidian 转向 Winc，并使用 AutoCorrect 处理中文排版；在新提交 [f9cac85](https://github.com/annouimo-web/writing/commit/f9cac8515b6df9e61edb63ff4fdef6d795d78b42) 中，《自由学习方案探索》的中文属性名之后的半角冒号变成了全角冒号。旧 YAML Front Matter 与英文 slug、publish 混合，PyYAML 解析在 slug 所在行失败。Cloudflare 公共站构建 1c0a02d1-4b8a-460a-8a5a-a2d9f076218b 因此在内容导入阶段停止，未发布该次静态产物。问题不在 Reader 的代码、Cloudflare 凭证或 Markdown 的正文渲染。

该问题的直接处理当然可以是改回冒号，但讨论转向更根本的问题：日常写作为什么需要维护这么多发布元数据？旧方案承袭 Hugo 和 Obsidian 时代的中文标题、副标题、发表日期、更新日期等字段。对于一个已明确将内容与网站工程分开的工作流，继续保留历史形式并无必然性。

讨论过程中考虑过将元数据从文章中抽出集中维护，以减少写作时接触发布配置的频率。研究者最终否定将发布信息移到 Website 或额外集中维护的方向，重新选择文章自身的 Front Matter：发表意图和文章内容本应由 Writing 表达，网站只消费已经明确公开的内容。不为了躲开一次格式化错误而引入新的索引、跨仓库管理责任或同步机制。保留 YAML 而非另造格式，理由是编辑器和通用工具的支持更广泛。统一英文属性名可以避免已观察到的中文冒号转换问题，但不能据此断言所有 AutoCorrect 格式化场景都不会影响 YAML。

进一步核查 Website 对标题、副标题的真实使用：旧导入器保留它们，前端最终以全角冒号连接两者，归档、文章页和 RSS 使用同一标题，并无独立副标题的展示语义；更新日期也没有实际展示价值。研究者指出甚至不需要可选 title，因为文件名本身已经表达文章标题。于是最终只保留 publish、date、slug 三个属性：

```yaml
---
publish: true
date: 2026-12-11
slug: free-learning
---
```

标题取文件名，分类取顶层目录；修改标题直接重命名文件，保持分类和 slug 即可维持原公开地址。普通未发表 Markdown 不需要任何元数据。是否发表及发表日期由研究者决定；slug 是唯一可能需要 AI 辅助生成的字段，研究者直接询问 AI、填入自己的文件即可，不必为了生成 slug 另让 AI 提交一次，更不必将 Writing 的日常历史变成写作与 AI 发布整理交错的历史。公开 Git 仓库中的未发表内容不因此具有保密性。

## 四、Git Hook：严格但不侵入写作

AI 曾提出取消 Writing 的 Git Hook，仅在网站构建时汇总错误。这在形式上减少了本地操作约束，却把内容问题推迟到正式发布，正是此次故障所暴露的弱点。研究者重新判断：元数据已只剩三项，Hook 确实有必要，且应该更严格。日常没有发表意图的文章依然可以直接提交；当作者主动决定发表时，阻止不完整或错误的声明是有价值的约束。

旧检查器使用正则表达式模拟 YAML 的简单顶层属性读取，既不能完整判断语法，也不能可靠防止旧字段或全角冒号造成的问题。新的校验器采用 PyYAML 的语法节点，严格限制字段、标量类型、重复属性、日期、slug、分类及 Front Matter 的完整边界；未加引号的 true/false 才是允许的 publish 表达。日期要求有效的 YYYY-MM-DD，slug 由小写字母、数字及连字符组成，最多六段，同一分类内不得重复。publish: true 必须提供日期及 slug；无发表声明不自动公开。存在 Front Matter 时即严格检查，不把未发表当成忽略错误格式的理由。

Hook 只读取 Git 暂存区中的可见 Markdown，汇总错误和文件位置，不自动改动原稿。缺 slug 时生成可复制给 AI 的标题提示，便于研究者自己完成填写。Website 构建执行同版校验并汇总错误，防止未安装 Hook 的客户端提交错误内容；为维持内容与工程的安全边界，Website 保留自己的受信任校验器副本，不在构建过程中执行 Writing 仓库中取回的脚本。同版校验的维护目前仍需同步，不另建一个跨仓库工具包。

研究者还指出 scripts、hooks、发布说明散布在写作根目录，对写作形成干扰。最终将它们集中到隐藏目录 .publishing/，包含 README.md、check.py、metadata.py、requirements.txt、hooks/pre-commit 和局部忽略规则，删除原 scripts/、.githooks/、PUBLISHING.md。根目录保留写作分类，发布机制在默认隐藏点文件的编辑环境中不再与文章争夺注意力。此处的整理不是取消发布机制，而是把它放到正确的使用边界内。

## 五、实际迁移：以研究者的最新版为准

AI 初次在 Writing 功能分支上迁移 18 篇 Markdown：9 篇保留发表日期和 slug，6 篇未发表文章移除空元数据，3 篇无需改动；迁移提交 [311496c](https://github.com/annouimo-web/writing/commit/311496cf838a72a51d67a83830c6c5f67047a00c) 的文章差异仅涉及头部。随后建立严格校验工具 [ad8bdcc](https://github.com/annouimo-web/writing/commit/ad8bdcc20b7f2f621cd3cd2b0e12106b8b36997e)。

但在候选等待合并期间，研究者已经在 main 上自行完成元数据迁移，并继续格式化正文、重命名《自由学习：从知识探索到知识重构》，将其发表日期明确设为 2026-11-21（[10e06ed](https://github.com/annouimo-web/writing/commit/10e06ed3ac7e68aa6bfc03d6d90a9b2d8f416a8e)）。这时 AI 原来的迁移结果已经不再是应当采用的内容版本。重新核对两边差异后，以研究者 main 为完整文章基线，只合入发布工具的变化。[Writing PR #4](https://github.com/annouimo-web/writing/pull/4) 采用 squash merge，最终提交 [61e0ea2](https://github.com/annouimo-web/writing/commit/61e0ea2fced45b35291c261740f566ea11e60279) 不包含任何文章变更，保留研究者最新的标题、日期和正文。这是内容所有权在实际协作中的一次体现：AI 不因为先做了迁移，就要求作者接受自己的旧快照。

本地环境方面，初版建议以系统 python3 创建虚拟环境。研究者指出 macOS 的系统 Python 仍为 3.9，希望使用 uv 的 3.14。于是 Hook 改为 uv run --no-project --isolated --managed-python --python 3.14，使用 requirements.txt 安装并缓存依赖，PyYAML 升至 6.0.3；显式补充常见 uv 安装路径以兼顾图形 Git 客户端。缺 uv 则阻止提交，不回退到系统 Python。无需替换系统 Python 或手动维护虚拟环境，用户更新仓库并设置 core.hooksPath 为 .publishing/hooks，安装 uv 管理的 Python 3.14 后，实际运行 Hook 并反馈成功（[06b92ef](https://github.com/annouimo-web/writing/commit/06b92ef630c742944b1b647ac7bf8f74aa81bfbe)）。尚未独立验证 AutoCorrect 对新英文属性的所有格式化场景，不把用户的 Hook 成功反馈扩大为对格式化工具的完整验证。

Website 的 [65f6c34](https://github.com/annouimo-web/website/commit/65f6c34b5a3522d46781274bff0c3d06118d1601) 删除旧字段兼容、以文件名取标题、同步严格校验，并加入元数据单元测试。两仓库的迁移无法在 Git 中原子完成，因此候选预览先读取固定的 Writing 候选提交；Writing main 迁移完成后移除临时来源，恢复正常读取 main（[3d3947c](https://github.com/annouimo-web/website/commit/3d3947ca6a415f74a3736b5108d99af00abf9f43)）。没有改变日常 Writing 提交不触发部署的原则。

## 六、正式部署、仓库整理与当前基线

Website 的[预览](https://github.com/annouimo-web/website/actions/runs/48685849360)和[完整发布检查](https://github.com/annouimo-web/website/actions/runs/48685856183)通过。研究者确认本地 Hook 成功并要求继续正式发布；AI 核对 Writing 最新差异只涉及运行环境，再合并 [Website PR #18](https://github.com/annouimo-web/website/pull/18)（[9dcab57](https://github.com/annouimo-web/website/commit/9dcab57e5ad5ee8cc9c9777331cc8aee52cbbcad)），由 main 的既有 Cloudflare 集成自动触发两套构建，不再额外触发 Deploy Hook。

本次阶段总结时补查 Cloudflare：公开站构建 3a598fa5-a975-43a7-aa91-281eaa38ab49 于 12 月 11 日 09:05:19（北京时间）成功，日志明确记录导入 Writing 06b92ef630c742944b1b647ac7bf8f74aa81bfbe 的 9 篇文章、0 张图片，并完成 deploy command；管理端构建 f4ecadec-2687-421f-b9db-3437da697947 于 09:06:07 成功。两者触发提交均为 9dcab57。此前对话中的构建中状态至此得到实际结果，不再停留在仅触发成功的判断。未在本次总结中逐页进行生产浏览器验收。

阶段末，研究者提出集中清理各仓库分支。核查范围为 annouimo-web 下的 10 个仓库。判断是否合并不只看 ahead/behind：Notes 的一致连续、麦克斯韦及教学原则分支虽有独立提交历史，但 PR 已合并且主要成果与 main 的文件内容一致；此外仍有未合并研究记录和导数讲义原稿。研究者明确 Notes 本次先不动。已经整体归档的 legacy-blog、legacy-home、legacy-publishing 也不为整理分支重新启用。

Writing 的 ops/astro-production-publishing 已全部合并；migration/astro 仅留下废弃的迁移工作流和导数讲义少量旧排版修订，draft/free-learning-method-20261121 是 AI 修改讨论稿，均非现有文章的权威版本。AI 初次提出用 Tag 保留独有历史，研究者认为没有必要，直接删除即可。讨论明确：独有提交失去引用后不能保证未来恢复；为几乎不再需要的内容额外增加标签也是管理成本。研究者自行清理已决定删除的分支，AI 不重复操作。最终 Writing 只保留 main。

工程仓库继续采用 main + dev，不保留已完成的功能分支；内容仓库一般只需 main。Website 的两个旧功能分支已被研究者删除，AI 从最新 main 重建 dev；Reader 的功能分支已由研究者删除，AI 将落后两个提交的 dev 快进至 main；Gallery 的 dev 有两个未合并的纯文档整理提交，核对研究总结已经完整迁移至组织 records/（第二篇仅更新了交接链接），将 main 快进至 dev。不修改 Gallery 程序或数据，未单独核验这次文档提交是否触发及完成 Worker 自动部署。gallery-storage 的 legacy-archive 专门保留旧陈列室原始数据与迁移规则，不能当作普通冗余分支删除，也不与现行快照合并。

核对后的远程基线如下：

| 仓库 | 分支与提交 |
| --- | --- |
| Website | main = dev，[9dcab57](https://github.com/annouimo-web/website/commit/9dcab57e5ad5ee8cc9c9777331cc8aee52cbbcad) |
| Reader | main = dev，[a007ce0](https://github.com/annouimo-web/reader/commit/a007ce05e4764a1738ea689f715ee7b1d5c460bf) |
| Gallery | main = dev，[b2b62c0](https://github.com/annouimo-web/gallery/commit/b2b62c0585829608cdcc1b8c059eb0a737141ef5) |
| Writing | 仅 main，[06b92ef](https://github.com/annouimo-web/writing/commit/06b92ef630c742944b1b647ac7bf8f74aa81bfbe) |
| Gallery-storage | main 与 legacy-archive，保持原样 |
| 组织 .github | 仅 main，本次增加阶段总结 |
| Notes | 原有 8 个分支全部保留 |

上述六个非 Notes 仓库清理前共有 15 个分支，最终 10 个；Notes 的 8 个及三个归档仓库的 11 个未动。远端分支变化不等于自动删除研究者本地已有分支。本次没有继续处理 Routilet 或个人账户的其他项目。

## 七、阶段认识与停止点

这段历程从正式网站的可用性开始，逐渐回到工程服务的真实对象：人需要的是阅读、写作和发布的低成本体验，不是更完整的管理界面或更多控制字段。

阅读体验中，标题以正文自身的排版层级表达结构；Reader 中，工程状态有价值，但应当是稳定入口、按需获得的信息，而不是持续变化的状态装饰。网站部署的实际验收比模拟环境的成功更重要。写作则是更加清晰的例子：一次格式错误不是理由去建立更复杂的元数据管理系统，反而促使重新审视每个字段、每个检查的必要性。严格 Hook 与轻量写作并不矛盾——检查只针对真实的发布契约，普通文章没有额外负担，发布配置集中隐藏；作者对正文、标题及发表决定保持完整控制。

分支管理同样不是为保存所有过程而维护无数活动分支，也不能为追求分支数量最少而删除独有的研究成果或历史备份。没有价值的候选可以直接结束，有价值的研究材料则按实际归属保存。此轮工作到仓库清理后收束，不再为尚未出现的需求增加发布自动化、元数据索引或其他后台功能。

后续可从正常使用中观察 AutoCorrect 对新 Front Matter 的实际表现；若调整发布契约，须同步两处校验器。Notes 及旧讲义的去向另行讨论，不因本次整理重新启动该项目。当前组织架构总纲中仍有旧中文元数据、草稿及 Obsidian 转换的历史表述，宜在后续实际维护中按需同步；本篇仅新增阶段记录，没有借总结改写现行设计文件或过去的研究记录。
