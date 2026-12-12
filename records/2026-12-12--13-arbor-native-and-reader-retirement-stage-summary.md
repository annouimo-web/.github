# 阶段研究总结：从 Web Reader 到 Arbor 原生工程阅读器

研究范围：2026-12-12 至 12-13（北京时间），承接 [Reader 阶段建设总结](2026-12-10-reader-stage-summary.md) 与 [从源码审核到宏观工程认知](2026-12-10-semantic-tree-and-workflow.md)。由 ChatGPT（GPT-6.2）根据本轮完整建设讨论、可取得的前期对话、实际提交、历史调研、用户体验意见和发布记录整理。本文记录认识演进与阶段成果，不是开发任务或个人日记，不替代各工程现行设计。

## 一、再次改变产品载体：为什么不再做 Web Reader

Reader 的早期历史从 Claristruct 的强约束知识组织，经过本地工程阅读、Web Reader 和语义文件树，逐渐收敛到阅读真实工程与 Git 演进。12 月 10 日已取消复杂的注释专用阅读模式：人真正需要的是工程整体职责、重要建设方式及变化，而非逐行监督 AI 的实现。此前有关知识对象、覆盖检查、注释折叠及独立审核流程的研究仍有价值，但不再是必须保留的产品功能。

本轮重新考虑载体时，研究者指出，旧 Web Reader 已经不再承担 HTML 等内嵌网页预览的需求，继续采用浏览器作为运行环境的必要性减弱。相较于维持网站集成，实际更看重独立桌面软件的精美、流畅、快速启动、低内存和本地阅读体验。原生化不是把已有 Web 应用包一层桌面壳，也不是因为 Web 实现失败而放弃此前的研究成果，而是重新判断实际需求与技术边界。

先委托 Codex 调研 MyGo 原生窗口、中文文档与公式、只读代码与差异组件、自动操作及打包能力，并对旧 Web 版做真实操作与性能测量。[调研提交 b4e0bf8](https://github.com/Annouimo/Arbor/commit/b4e0bf8bc49f23f20d550c283284d45f96d13c22) 中的 [research.md](https://github.com/Annouimo/Arbor/blob/b4e0bf8bc49f23f20d550c283284d45f96d13c22/docs/agents/research.md) 与 [decisions.md](https://github.com/Annouimo/Arbor/blob/b4e0bf8bc49f23f20d550c283284d45f96d13c22/docs/agents/decisions.md) 保留了证据与早期迁移方案。调研证明基本能力可实现，但最初仍建议大范围沿用浏览器 Core 行为和 Website 分享入口；此后讨论有意改变了这一方案，不能以调研中的全部建议作为最终需求。

技术选定 Go 1.27.3、MyGo v1.0.0-beta.11 原生 UI 与系统 Git。MyGo 自身的文档、代码、Diff 和自动化能力优先使用；数学排版参考并适配 ArcMD 的纯 Go TeX 核心及必要字体，保留来源与授权；文件类型图标使用 Material Icon Theme，Huncrow 作为性能、Git 图与原生代码阅读的参考，不直接移植 AGPL 应用代码。没有引入 WebView、JavaScript 渲染运行时、第二套 Git 实现或专用服务。最终开发基线见 [b8275b7](https://github.com/Annouimo/Arbor/commit/b8275b75f66146ba55674fcfe777d4f075f82ec8)。

## 二、远程权威与语义阶段：从浏览仓库到阅读建设成果

研究者在讨论中明确了当前的高频需求：阅读远程 Codex 已提交的工程成果，而不是另做一个本地开发环境或 Git 客户端。由此取消原 Web 版复杂的匿名 API 限额、PAT、浏览器缓存、关注所有者、工程状态、分享路由与已读基准等设计。使用完整 bare clone，依靠系统 Git 读取固定快照、真实历史和差异；应用不维护工作树、不编辑或提交源码，首版不接入本地未提交工程。Git 凭据交给已有系统设施，不建立独立认证服务。

远程仓库是权威。获取更新由人主动触发，一次同步全部分支；远程删除、改写也应反映在本地引用。首次完整获取后可以离线阅读，没有阅读请求时不主动联网，不做后台轮询。失败应保留有效阅读现场，而非把已有内容清空。分支、文件及阅读位置按需要恢复，不为同步或任务跟踪建立另一套状态系统。[af5ebaf](https://github.com/Annouimo/Arbor/commit/af5ebaf)、[abd7eb7](https://github.com/Annouimo/Arbor/commit/abd7eb7)、[67b07b4](https://github.com/Annouimo/Arbor/commit/67b07b4) 记录这一收敛。

研究者更关心一次有意义的建设阶段，而非所有细碎的技术提交，但强调不能因此隐藏真实 Git 拓扑。形成根目录 commits.toml 的最小语义提交格式，只用 title 和 summary 表达当前成果；在实际阶段提交中更新即可，普通提交无需标注，不把整个历史复制到文件，也不填写文件自身所属提交的 SHA。读取固定快照并依据真正新增的标注识别语义阶段，普通提交仍然真实可见、可选择，分叉与合并保留 Git 父子关系。不把继承的标注误当成新阶段；合并时如果确实写了新的集成成果，可以形成语义阶段。未标注的分支末端也可阅读。语义是对真实事实的补充，而不是另一套权威历史。

版本选择进一步收敛为顶栏单排分支阅读单元：各分支独立记忆阶段与现场，横向切换分支，纵向切换阶段。点击当前分支打开真实历史图；差异默认比较相邻阶段，不建立任意两个版本的比较面板、独立已读状态或审核门禁。处于分支最新阶段时，获取更新后可继续看新阶段；中途阅读时保留现场。这个界面取舍与传统 Git 管理工具不同：它不负责操作仓库，而是帮助人连续认识工程的变化。[72469a0](https://github.com/Annouimo/Arbor/commit/72469a0)、[cbaf7a2](https://github.com/Annouimo/Arbor/commit/cbaf7a2) 为相关设计入口。

## 三、语义树、阅读空间与继续做减法

承接前期语义文件树经验，保留根目录 semantic.toml，用真实路径补充 name、method、leaf，不要求所有文件有语义。新增根表 columns，按顺序选取需要重点认识的真实目录，平铺关注列与根目录树；不生成独立虚拟能力对象，不改变实际父子关系，不设固定列数门禁。没有标注的普通仓库仍可直接阅读。早期 Web 版曾允许配置中的不存在路径成为虚拟计划节点，本轮取消：需要提前表达工程结构时，真实目录或文件及必要注释已经足够。

工程树默认利用整个桌面工作区，按实际字形、文字换行、整列可用高度安排展开，优先呈现宏观职责与重要变化；leaf 控制自动展开的认识粒度，人仍可自行打开。尽量一屏了解结构是一项体验目标，而非强制约束或自动检查。无 columns 的普通树保持紧凑，不将名称与说明强行分散到整个屏幕。打开文件后使用独立阅读层，保留顶栏及返回时的工程树现场；修改的文本默认左右分栏 Diff，新增、删除、未变化的整文件直接阅读，删除文件取上一阶段的内容和资源。原生 Markdown、常用公式、代码高亮和图像按实际需求支持，不恢复 HTML 执行或 PDF 嵌入。

设计过程中还取消了针对 agents/ 的特殊弱化和默认分类。研究者此前已逐步认识到，重要代码可能位于 AI 专用目录，按人与 AI 的分工组织文件反而妨碍认识真实工程。通用协作约定在 [knowledge 2140b91](https://github.com/Annouimo/knowledge/commit/2140b91150806e8ce296e25c4b2cf78cf3ec411b) 中改为按工程职责和实际用途组织，不要求 AI 专用目录，不回头机械迁移旧资料。Arbor [013469a](https://github.com/Annouimo/Arbor/commit/013469a) 同步这一共识。文件树的职责不是判断哪部分代码属于人，而是表达真实工程。

相关设计提交：[ba71cd6](https://github.com/Annouimo/Arbor/commit/ba71cd6)、[837402e](https://github.com/Annouimo/Arbor/commit/837402e)、[0173755](https://github.com/Annouimo/Arbor/commit/0173755)、[d693ffa](https://github.com/Annouimo/Arbor/commit/d693ffa)、[3149c25](https://github.com/Annouimo/Arbor/commit/3149c25)。

## 四、协作方式在真实产品中的检验

本轮不先写完整接口文档，也不把任务切成许多需要研究者逐一确认的实施阶段。讨论确定的是目标、交互、关键架构和重要边界；相应源码中的注释与语义文件承载这些共识。Codex 负责实现、细节选型、测试、真实运行、截图和性能采样，阶段成果以 Git 提交及 commits.toml 记录。研究者实际体验并提出产品意见；ChatGPT 对照源码、真实 Git 关系与已有共识审核，再把需要延续的意见放回相关工程文件。

首版由 Codex 一次性完成，系统 Git、语义树、原生阅读、工作区、历史图和构建成果分别见 [3f5cafe](https://github.com/Annouimo/Arbor/commit/3f5cafe)、[a57be43](https://github.com/Annouimo/Arbor/commit/a57be43)、[e8c8247](https://github.com/Annouimo/Arbor/commit/e8c8247)、[7f6afd1](https://github.com/Annouimo/Arbor/commit/7f6afd1)。

研究者认可首版的大部分基础能力，但对顶栏密度、列布局、Git 变化表达、拓扑图及动态体验提出修改意见。不是另写一份巨大的需求清单，而是在对应源码中补充已确认的产品方向：[b7377a9](https://github.com/Annouimo/Arbor/commit/b7377a9) 更新现有注释、协作约定和阶段标注，未改运行逻辑。第二轮 [bc559b1](https://github.com/Annouimo/Arbor/commit/bc559b1) 与 [26f1d66](https://github.com/Annouimo/Arbor/commit/26f1d66) 将合并继承与真正的集成标注分开，按真实双快照获取路径与增删行数，处理文件与目录互换等边界；文件树从分散卡片转为统一阅读空间，以名称颜色表达 Git 状态，目录折叠时汇总后代变化，展开后避免重复统计。关注列共用树节点，按整列空间展开；切换快照先准备目标，再替换现有内容，避免混合版本和空白过渡。Git 图使用实际多父关系，普通提交弱化而不隐去，分支头及合并可识别。

第二轮审核后，研究者明确宽窗口才是主要使用场景，不值得专门投入窄屏优化；其余已相当满意。保留整体视觉与资源效率，继续打磨标题基准、语义名称字重、长文滚动、动态稳定性及复杂分支图即可。[cb97bde](https://github.com/Annouimo/Arbor/commit/cb97bde) 再次只更新相关设计表达。最后实际实现 [1a1cc66](https://github.com/Annouimo/Arbor/commit/1a1cc66) 已获研究者体验认可，决定停止集中建设、准备发布。

这里值得保留的是协作分工而不是将每次设计注释提交制度化。重要决策及难以从代码恢复的理由值得沉淀；一次性任务完成后不必永久维护其全部验收清单。真实代码、Git、语义结构、运行证据和人的判断相互补充。AI 自主实施不等于不审核，人的审核也不等于逐项监督实现。此次是具体产品中的有效实践，不能仅凭一次成功就断言方法适用于所有工程。

## 五、性能、品牌与停止点

调研记录中，旧 Web 版在 2 核、8 GiB Linux 云容器、headless Chromium 的独立新进程场景中，冷启动至空工作区可操作中位数为 911 ms；显示 README 后整体浏览器进程 PSS 约 299 MiB，短时空闲单核 CPU 约 1.3%。原生第二轮交付的 Linux 虚拟显示实测为：六次新进程、文件缓存已热，顶栏可见中位数 142.5 ms，树可见 258.9 ms，稳定 PSS 64.2 MiB、RSS 102.2 MiB，15 秒静置未检测到应用 CPU 时间增量（不计 X Server）。阶段、分支与目录动作有较快首个视觉响应，部分长文滚动的相邻像素变化间隔仍达到约 80–100 ms。后者不是显示器真实帧时间。两组启动定义、宿主开销、快照及缓存条件并不完全相同，不能据此给出严格加速倍数或证明 macOS 实际帧率，也未为正式 Release 重新执行同口径测量。

研究者没有要求追赶某个宣传数字，而是保留已有资源优势，针对肉眼可见的不连贯做实际优化。窄窗口、其他平台、自动更新等没有当前需求的方向不继续投入。最终用户的实际使用认可，而非全部候选性能指标达标，成为产品阶段的停止点。

原生应用已经不属于 Web 工程，研究者选定名称 Arbor，并把仓库所有权移回 Annouimo；原 Claristruct、Reader 的 Git 历史均保留。图标讨论提供四个方向，研究者选 B「生长」，采用青绿色有机枝干、叶片与底部层次。ChatGPT 根据原型重绘 SVG，Codex 完成正式图标集成。设计 [cc10568](https://github.com/Annouimo/Arbor/commit/cc10568)，实现 [9670d97](https://github.com/Annouimo/Arbor/commit/9670d97)：统一窗口名称、Go module、应用标识、构建配置，若不存在 Arbor 工作区则复制 Reader 的配置、裸仓库和阅读现场，保留旧数据。

## 六、正式发布与旧 Web Reader 退役

发布沿用已经在配置中确定的 0.2.0（此前仓库有 Claristruct Alpha 历史），不另建仓库或重新编号。研究者确认产品可发布后，ChatGPT 在 AGENTS.md 写入必要发布策略 [8bcbadf](https://github.com/Annouimo/Arbor/commit/8bcbadf)，Codex 建设简单的 GitHub Actions 候选打包流程，以锁定的 MyGo CLI 在 macOS、Linux Runner 上分别构建。没有新建自动更新系统、签名基础设施或下载服务。

[正式版本 Arbor v0.2.0](https://github.com/Annouimo/Arbor/releases/tag/v0.2.0) 于北京时间 12 月 12 日 20:59 发布。标签、当时的 main 与 dev-native 都指向 [752c57f](https://github.com/Annouimo/Arbor/commit/752c57f2b9ee121fb4023a610465124fdd7e575e)。正式包包含 Apple Silicon DMG（5,606,912 字节）、Linux amd64 DEB、TAR.GZ 和统一 SHA256SUMS。macOS 采用 ad hoc 签名，未公证，README 与 Release 准确说明 Gatekeeper 限制和运行条件。[双平台构建](https://github.com/Annouimo/Arbor/actions/runs/48976712519) 与 [草稿产物上传](https://github.com/Annouimo/Arbor/actions/runs/48977091200) 均核对为成功；检查包括 Go 测试、MyGo vet、挂载 DMG、签名与标识、实际安装 Linux 包、启动、许可资源、构建 SHA、正式包关闭调试入口及统一摘要。没有再次独立下载并运行发行包，不能把 CI 启动测试当作完整 macOS 实机验收。项目自身许可证仍未选定，第三方来源与许可保留；公开源码不自动等同于开放授权。

待独立应用正式发布后，才开始 Website 的减法。研究者确认软件栏目只展示具体软件及下载、GitHub 入口，研究栏目直接链接研究仓库；不保留旧 Web Reader 路由、兼容跳转、模拟 Git 预览或与 Arbor 的浏览器联动，不改变其他网站功能。ChatGPT 提交设计 [feabf03](https://github.com/annouimo-web/website/commit/feabf039026d8f68580efd60420946dcc77ab676)，同步组织架构 [f0db39b](https://github.com/annouimo-web/.github/commit/f0db39b286ef09891e378c6b2cdf0cd296a37952)，Codex 一次性实现 [ec1a3f7](https://github.com/annouimo-web/website/commit/ec1a3f73b36400f479bc2e6988dc5ffde8886664) 与 [9d9443c](https://github.com/annouimo-web/website/commit/9d9443c3ac2911a7a69050232cd5dc42ba0a7669)。

相对退役前 8fc8686，Website 共变动 58 个文件，完整删除 36 个，新增 79 行、删除 3464 行（含测试、锁文件和说明），文件总数从 178 减至 142。旧 Core Git 依赖与四项不再需要的直接依赖声明删除，锁文件同步更新；公共布局、控件、Markdown、KaTeX 和高亮中仍被 Writing、Gallery 使用的部分保留。测试从要求旧页面存在改为要求旧路由、链接与界面标记不再生成；其余网站回归保持。[Release Check](https://github.com/annouimo-web/website/actions/runs/49040188532) 和 [GitHub Pages 预览](https://github.com/annouimo-web/website/actions/runs/49040189073) 均通过，研究者实际查看预览并批准合入 main，随后明确确认正式部署完成。助手未独立取得生产 HTTP 响应；部署完成依据研究者确认，而非额外 Cloudflare 实测。没有修改 Cloudflare 配置、Worker、数据或域名。旧代码保存在 Git 历史，未删除 Arbor 仓库。

## 七、阶段收尾与后续维护

| 工程 | 收尾基线 | 结果 |
| --- | --- | --- |
| Arbor | v0.2.0 / 752c57f | 首个原生正式版，发布标签保持不变 |
| Arbor | main = dev / [da26d7b](https://github.com/Annouimo/Arbor/commit/da26d7b66175fd34b42455fd922d6fe1d80a0e17) | 精简 AGENTS.md，发布候选流程适应长期 dev |
| Website | main = dev / 9d9443c | 旧 Web Reader 退役，研究者确认部署完成 |
| Web 组织 | f0db39b（本文入库前） | 网站不再维护 Reader 前端或 Core |

Arbor 原 dev 的 b4e0bf8 是发布提交的祖先，发布时 dev-native 与 main 相同；收尾将 dev 与 main 无强制推送地更新到同一维护提交，没有独立成果需要保留在旧分支上。当前连接器不能删除分支，dev-native 暂仍指向 752c57f，可由研究者删除。维护提交只改 AGENTS.md、发布工作流的触发分支及阶段语义，不改变应用或已发布安装包；对应 [候选构建](https://github.com/Annouimo/Arbor/actions/runs/49041922945) 随后核实已成功完成，构建提交为 da26d7b；没有重新发布正式版本。今后日常维护进入 dev，重要成果经人工确认后合入 main，发布基于已验证候选与明确授权，不自动公开 Release。

本阶段以真实产品发布及旧系统退役为停止点。Arbor、Website 均转入正常使用和按需维护，不预设 v0.3.0，也不以进一步减少代码、统一所有历史目录或完善方法论为单独建设目标。阶段总结作为历史认识的记录留在 Web 组织 records，因为这段研究起源于该组织并改变其工程边界；Arbor 的当前规范仍独立维护于自身仓库。

本次总结复读了前一阶段研究记录、原生化调研、现行源码设计与协作约定，并核对固定提交、发布资产、CI 结果及分支状态。早期讨论依据可取得的对话与提交记录整理，不宣称逐字重现全部对话；未重新运行所有应用、回归测试或性能测量。历史方案与当前要求的区别以各工程现行代码及约定为准。
