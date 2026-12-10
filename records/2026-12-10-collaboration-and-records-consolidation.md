# 从跨仓库协作约定到研究记录归属

研究日期：2026-12-10。本轮以个人网站建设的阶段收尾为主，同时参考电推进研究中的协作实践，由 ChatGPT（GPT-6.2）依据本轮对话、仓库文件及实际提交整理，供回顾与下一轮 Reader 开发接手。本文记录认识和决策的形成过程，不代替现行协作约定。

## 从各项目的经验到通用协作约定

此前个人网站和电推进已经形成不少相通的协作方法，但分别维护在网站组织级 collaboration.md、各工程 AGENTS.md 及研究项目的说明中。研究者提出应跨仓库维护真正通用的约定。AI 核查这些文件及近期研究记录，发现控制认知投入、真实成果表达、源码注释与增量审核、外围自治、阶段总结等认识有共同基础，而预览、生产权限、研究者独立复述等具体方法仍有项目特有的适用条件。

AI 最初建议另建共同约定入口。研究者指出已有 [Annouimo/knowledge](https://github.com/Annouimo/knowledge)，只是长期未真正用起来。该仓库原有六篇方法论文档，涉及人与 AI 协作、知识组织、复杂度、学习研究、产品实践、规格验证等。内容不乏有价值的认识，却不适合全部作为日常协作上下文。

随后几次起草暴露出不同的问题：

- 第一版将认知价值、合理委托、实践驱动、实质精简等八项原则并列，研究者指出没有突出重点。AI 尝试建立目标、认知方法与实践演进的逻辑关系，研究者再次纠正：这是方法论，应放在其他文档，而 AGENTS.md 要写核心的具体方法。
- AI 改为按接手、讨论、建设、审核、记录等过程组织，仍写出四个部分、十五条。研究者认为太长，指出“接手时先了解主线”之类基本要求无需重复，而研究记录是本项目特有的方法，值得明确提醒。
- 最终明确筛选标准：协作约定应针对 AI 容易忽略、且会造成实际协作偏差的问题，不追求覆盖 AI 工作的全部流程。保留控制研究范围而非牺牲理解质量、及时把共识落实到真实成果、避免平行文档和无意义的注释重写、核心与外围的不同维护方式、源码按工程职责组织，以及三项研究记录要求。

研究者认可精简版，写入 knowledge/AGENTS.md（[a3dc40a](https://github.com/Annouimo/knowledge/commit/a3dc40a3cc7a70ea24b6b234525673267c2759dc)）。讨论仓库其余内容时，AI 一度提出将六篇旧文档归并为三个长期主题；研究者认为目前只有 AGENTS.md 真正有用，其他方法论等认识稳定后再整理。于是仅保留 AGENTS.md 和简短 README，旧文档通过 [Git 历史](https://github.com/Annouimo/knowledge/tree/702eaf09ec681eb0519c74e5f72902f131c244fb) 保留，不建立额外归档目录（[d45d1e9](https://github.com/Annouimo/knowledge/commit/d45d1e9977911145dde4255dfc96c0a223959e9f)）。

## 让约定实际参与协作

采用普通链接引用：网站各工程主动读取组织级约定，组织级约定及电推进项目主动读取 knowledge/AGENTS.md。不复制文件、不锁定规范版本、不建立同步脚本或门禁。共享内容在适用范围内集中维护，项目特有约束留在本地。

研究者提出，控制规范自身膨胀也属于 AI 容易忽略的问题，应纳入通用约定。最终补充：只保留有长期价值且 AI 容易忽略的要求，按适用范围集中维护，更新时优先修改、合并或删除，而非不断追加。

这一轮实际整理六个仓库，而非只增加链接：

- knowledge 增加规范维护约定（[9ddf581](https://github.com/Annouimo/knowledge/commit/9ddf581)）。
- 网站组织级协作约定大幅删减，保留人与 AI 在网站设计中的分工、实际前端预览和生产安全边界（[281c8fc](https://github.com/annouimo-web/.github/commit/281c8fc)）。
- Website 保留工程结构、共享组件、开发预览和发布验证要求（[3c5a3fa](https://github.com/annouimo-web/website/commit/3c5a3fa)）；Reader 保留 Core 职责、固定 Git 版本和公开性边界（[d3c86b1](https://github.com/annouimo-web/reader/commit/d3c86b1)）。
- Gallery 将 AGENTS.md 中重复的业务设计细节删减，继续保留真实生产数据、人工审核、执行前备份、事务、后备份失败处理与恢复等关键安全要求（[b9f5459](https://github.com/annouimo-web/gallery/commit/b9f5459)）。
- 电推进保留小专题推进、研究者独立复述、直观理解与验证，以及研究纪要的独特用途；README 中面向研究者的研究原则未借此重写（[9a0cc38](https://github.com/Annouimo/electric-propulsion-lab/commit/9a0cc38)）。

规范本身应继续受实际协作检验，不因一次错误就不断增加约束。此次不集中改造其他工程。

## 阶段研究总结为什么不能按工程仓库分散

研究者指出个人网站的阶段总结有的在 .github，有的在 Website，归属不合理。AI 核查网站四个仓库，发现 docs/agents/ 同时承载阶段总结、局部探索、实现交接和设计草案。

讨论首先明确两种记录的不同组织依据：局部研究笔记与 AI 自治工作材料就近积累；阶段研究总结记录一段研究历程，由研究者主动触发，不能仅以修改了哪个工程判断归属。个人网站是同一研究主线，Website、Reader、Gallery 是工程分工。相反，Routilet 的各独立应用未必都属于同一研究主线，不能机械地按 GitHub Organization 集中。

AI 最初建议 docs/research/。研究者指出 research 命名不准确，并认为阶段总结不是普通工程文档，适合放在根目录。比较多个名称后，最终确认使用 records/，按研究主线集中保存，避免过于分散。AI 之前仅检查 Routilet 组织仓库的 agents 路径便误判没有记录；补查十个仓库 main，发现 Observer 有研究成果索引和独立研究分支，尚未核查全部历史分支。研究者明确本次不迁移 Routilet，仅整理个人网站和电推进研究。

由此形成当前区分：正式成果按工程职责组织，自治研究笔记就近放在 agents/，阶段研究总结按研究主线集中在相应仓库根 records/，个人研究纪要归入个人日记。没有新增全局记录仓库、统一模板、元数据或索引系统。

## 实际迁移与边界

个人网站原有 11 篇组织级记录、Website 的 1 篇 Reader 阶段总结、Reader 的 7 篇研究记录、Gallery 的 2 篇阶段总结，共 21 篇集中到 [records/](./)。保留原文件名、日期和正文，不按子项目继续分目录。跨仓库相对链接改为同目录链接或来源仓库的固定 Git 版本。目标文件保存后删除开发基线中的原件；局部原型、Git 面板实现记录、Core 草案和交接、Gallery 技术试验及正式生产维护交接均留在原工程。

电推进原 docs/agents/ 整体迁至 [records/](https://github.com/Annouimo/electric-propulsion-lab/tree/a4d16bc30b81dcf3f18e06743e860ef43d019ec5/records)，实际为 33 篇记录及一篇目录 README，保留日期分组与研究历程的连续性。早期 Claristruct、Reader 和协作方法探索不另行拆出，专题内 agents/ 保持不动。更新现行 README、AGENTS.md 和已发现的相关链接；历史叙述中的旧路径保留其当时语境。

迁移提交：

| 仓库 | 提交 |
| --- | --- |
| knowledge | [6a808ef](https://github.com/Annouimo/knowledge/commit/6a808ef) |
| 网站组织 | [d829b50](https://github.com/annouimo-web/.github/commit/d829b50)、[94a1e29](https://github.com/annouimo-web/.github/commit/94a1e29) |
| Website | [0a36900](https://github.com/annouimo-web/website/commit/0a36900) |
| Reader | [0ec0739](https://github.com/annouimo-web/reader/commit/0ec0739) |
| Gallery | [b2b62c0](https://github.com/annouimo-web/gallery/commit/b2b62c0) |
| 电推进 | [a4d16bc](https://github.com/Annouimo/electric-propulsion-lab/commit/a4d16bc) |

已通过 GitHub 文件树核对记录数量、迁移后的目录及各工程保留的工作材料，未逐一验证全部外部链接。Website 与 Gallery 的 main 未修改，旧记录随日后正常合并清理。此次没有改程序行为、操作生产或修改 Routilet。通用约定已明确 records/ 的归属，网站组织级约定指定 .github 为个人网站阶段总结入口。

## 下一轮：回到 Reader 的实际优化

本轮结束时，研究者认为阶段收尾已基本完成，希望下一轮开始 Reader 的具体优化。此前 [Reader 阶段建设总结](2026-12-10-reader-stage-summary.md) 已保存产品形态、实际 GitHub 数据接入、Git 面板、注释阅读和源码审核的探索过程。本轮不重新设计 Reader，也没有实施任何新的 Reader 功能。

结束前重新核对开发基线：

- Website 的 dev 与 feature/reader-next 均为 [0a36900](https://github.com/annouimo-web/website/commit/0a369007521a1a54b188ed436c64c4eff6575b51)，可以直接从已有 feature/reader-next 开展前端优化；[前端源码](https://github.com/annouimo-web/website/tree/feature/reader-next/src/public/sections/software/reader)。生产 main 仍为 556861d。
- Reader Core 的 main 与 dev 均为 [0ec0739](https://github.com/annouimo-web/reader/commit/0ec0739c827ac17215514fd9252a9151486ea877)。Website 的运行依赖仍锁定旧的功能提交 1b00848，本轮文档调整未改变该依赖。
- Gallery 的新约定及记录清理仅进入 dev；与 Reader 优化无关的生产工作不在本轮范围。

下一阶段宜由实际使用发现问题，而非预先罗列完整功能清单：重点观察目录与正文阅读、注释与代码展开、变化提示、Git 面板的实际操作体验；匿名请求、高亮加载及缓存成本按真实反馈处理。更多文件类型及 HTML 预览暂不先行扩大范围。具体优化内容尚未讨论确认。

接手时使用 [开发预览](https://annouimo-web.github.io/website/public/software/reader/) 并核对 [revision.txt](https://annouimo-web.github.io/website/revision.txt)，结合真实公开仓库开展优化。前端和 Core 的工程边界保持不变；必要时先在真实源码中用简洁注释表达重要设计，实施时保留仍有效的表达，按实际预览及 Git 变化审核。不要为了落实规范而另开集中整理阶段。

尚有低优先级遗留：Core 的 src/agents/ 仍含正式实现，Reader README 的历史记录入口仍指向 docs/agents/，Website README 的软件、研究栏目状态和阶段描述有滞后，可在实际开发中顺手修正。最终完整回归尚未确认，本轮也未验证最新共享预览是否成功；正式发布前仍须完成必要检查并获得人工批准。这些不构成开始下一轮开发的障碍。

本轮最重要的收敛不是目录或文件数量本身，而是将协作约定限定为真正需要提醒 AI 的具体方法，将研究记录按研究主线集中，同时让工程成果继续按实际职责演进。下一轮应在正常产品建设中检验这些约定是否真的有价值。
