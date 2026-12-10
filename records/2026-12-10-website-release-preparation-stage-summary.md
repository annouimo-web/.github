# 从工程认知到日常使用：Reader 完善与统一网站发布准备

研究日期：2026-12-10（北京时间）。承接[语义文件树与协作方式的简化](2026-12-10-semantic-tree-and-workflow.md)、[Reader 阶段建设总结](2026-12-10-reader-stage-summary.md)和[协作约定与记录归属](2026-12-10-collaboration-and-records-consolidation.md)。由 ChatGPT（GPT-6.2）根据本轮对话、用户实际预览反馈、仓库源码、提交和工作流记录整理。研究者于本轮结束时明确停止功能开发并触发阶段总结。历史讨论和候选方案不作为现行要求。

## 一、回到真实工程：减少理解和操作成本

上一阶段已经放弃专门的注释阅读模式，确定语义文件树、普通源码及 Git 变化作为主要工程认知入口。当时的功能及测试基线为 Website 的 [5f6e45c](https://github.com/annouimo-web/website/commit/5f6e45c)。本轮不再研究如何建立一套更完整的知识管理机制，而是继续使用 Reader，解决实际操作中暴露的问题。

先按照工程职责调整 Reader 前端：应用与会话协调归 app/，仓库、设置及链接归 workspace/，目录导航、阅读、Git 分别组织；没有以人和 AI 的分工划目录，也没有继续以减少文件数量为目标。相应重组见 [3752e9a](https://github.com/annouimo-web/website/commit/3752e9a)。这使后续操作和显示方式的修改大体可以限制在相应模块，不需要重新理解整个工作区。

版本交互也需要明确几个不同的对象：追踪分支、实际阅读的固定提交、远端最新提交和本地已读基准。研究者关注的是理解 AI 对工程做了什么，而不只是浏览 Git 历史。历史记录不必一直占用工作区；移入弹窗，保留真实提交关系和按需加载。目录与正文默认呈现相对已读基准的净变化，不再额外维持一套常驻比较面板。历史选择和手动 SHA 输入仍能打开固定版本，删除文件可以读旧版本；切换分支或获取更新不应无意中改变当前阅读。相关建设见 [ebaf30b](https://github.com/annouimo-web/website/commit/ebaf30b)、[cfd3358](https://github.com/annouimo-web/website/commit/cfd3358)。

AI 一度把顶栏操作设计成检查更新、查看更新和标记已读的视觉组合，研究者指出语义和排列仍不清楚。最终将“获取更新”（获知远端状态）与“阅读最新版”（切换到已经获知的提交）作为同一位置的不同动作，“标记已读”始终是独立的基准操作，历史图标与更多菜单置后。标记已读不是代码质量审核通过，更不代表允许发布生产。低频的清除基准放入历史菜单，完整 SHA 直接输入，不再额外折叠。实现见 [3cedbb8](https://github.com/annouimo-web/website/commit/3cedbb8)。

差异认知也从单纯的文件内容扩展至语义属性：职责、建设方式、末端目录定义发生变化时，应能在阅读界面中识别，不必逐行阅读 semantic.toml。正文变化的增删行数有价值，但批量逐文件请求的成本较高，先采用有限的自动分析及打开文件时按需统计，不为一次目录浏览读取所有前后版本正文（[5379539](https://github.com/annouimo-web/website/commit/5379539)）。目录和文件仍保持固定快照关系，没有改变 Core 与前端的职责。

期间暴露了旧面包屑选择器残留、窄屏返回路径及深色主题兼容等问题。修复 [6d34a32](https://github.com/annouimo-web/website/commit/6d34a32)、[152d390](https://github.com/annouimo-web/website/commit/152d390)；研究者确认 Noir 下的显示问题改善。主题继续使用 light-dark()，通过明确声明活动 color-scheme 解决兼容问题，不因一个浏览器表现而重新建设主题系统。

## 二、重要文件的含义：为人理解工程服务

随着语义文件树的实际使用，研究者提出希望为重要文件提供更明确的图标，并扩大辅助文件与外围目录的识别范围。AI 最初把 README、AGENTS、semantic.toml、项目定义、构建入口和程序入口一并视作重要文件，偏向传统代码编辑器对于工程文件的分类。

研究者指出：package.json、pyproject.toml、Cargo.toml、go.mod、pom.xml 等文件对 AI 建设和维护工程重要，却不一定对人理解工程重要。他还专门追问 Makefile、CMakeLists.txt、Justfile 与程序入口的区别。讨论明确构建入口描述如何构建、执行任务或维护工程，程序入口则可能帮助理解程序如何运行；两者不应因都具有“入口”性质而获得相同的阅读权重。

由此形成关键判断：Reader 的默认排序应当依据人理解工程的价值，而不是文件对工程运行的重要程度。

- 工程介绍、架构与设计、共同协作约定通常值得优先阅读；AGENTS.md 虽主要供 AI 使用，但承载了双方确认的协作方法，仍具阅读价值。
- main.c、main.py、main.rs 等典型程序入口可以优先；index.ts、lib.rs、mod.rs、__init__.py 等模块入口有独立图标，但可能只是集中导出，不能默认都提升排序。
- semantic.toml 的原始文件归辅助内容，因为 Reader 已把它表达的信息呈现在目录中；项目清单、构建入口、锁文件、工具配置等同样默认紧凑显示。
- agents、归档、日志、资源、缓存、生成物及其他外围目录可采用较积极的默认弱化规则，但不隐藏文件，不默认弱化 docs、tests、scripts 等具有广泛实际阅读价值的目录。工程明确登记的语义优先于通用分类。

图标表达文件职责，排序表达阅读价值，文件名及变化标记表达 Git 变化，三者不必绑定。特定文件类型可以有颜色和特殊图标，而无须增加更多标题、标签或强调样式。正常区域按重要入口、语义登记顺序、普通目录与普通文件排列；普通名称采用自然排序。辅助文件与外围目录共用紧凑区域。当前阅读路径、实际变化或明确语义可以提升默认外围内容；离开路径或确认已读后，若无其他提升条件，仍回到紧凑区域。不为这种临时状态新增持久化设置。研究者进一步建议连正常与紧凑区域的分割线也取消，只用密度和少量留白区分。

这些决定集中落实于 navigation/classification.ts、model.ts、navigation.ts 和 icons.ts，避免排序与图标各自维护一套文件识别规则；没有扩展 semantic 格式、建立覆盖门禁或增加人工排序字段。实施与测试见 [b29787c](https://github.com/annouimo-web/website/commit/b29787c)、[786fe7f](https://github.com/annouimo-web/website/commit/786fe7f)。研究者在实际体验后认为已经比较好，开始转入发布准备。

这一阶段与此前语义文件树的认识相呼应：人需要低成本看到工程的主要结构及变化，而 AI 可以自行处理大量运行配置与外围材料。通用分类只是阅读的默认辅助，不能替代具体工程的真实语义。

## 三、从 Writing 发布到公开网站部署

准备发布时，研究者主动提出核对网站图标、管理端手动部署按钮及以前计划但未完成的任务。AI 复查组织记录与实际代码，发现软件与研究精选入口已实现，而一些文档仍称其为占位。旧计划不应全部在发布前重新捡起：只处理当前确有需求的缺口，旧讲义迁移、搜索、轻量详情弹窗等留待以后；不重新建设公共组件包，不为 Reader 引入独立服务。

标识仍采用 A3「循生」。仓库保存的参考原稿与现有 SVG 基本造型一致，没有重新设计品牌；补齐公共 HTML 的 favicon，使用同一标识来源并适配明暗显示。README、部署说明及 Reader Core 固定依赖亦进行收尾（[65cf627](https://github.com/annouimo-web/website/commit/65cf627)）。小尺寸与不同浏览器中的最终标识表现仍宜通过实际使用观察。Website 建立 [发布候选 PR #13](https://github.com/annouimo-web/website/pull/13)，此时未合入生产。

Writing 的既定方式是日常提交只保存内容，正式网站构建时重新拉取最新公开内容。AI 最初建议在管理首页提供“写作发布”按钮，随后提出显示 Writing 的已部署及最新提交。研究者纠正了功能定位：这次操作本质是构建，影响范围并不限于写作。

于是将功能重新定义为“网站部署”，与陈列室并列，在管理端提供独立页面。Website 和 Writing 是同一次公开站构建的输入，不为每种内容源建设独立发布系统。页面对照正式站 build-info.json 和两个仓库 main 的提交，展示版本差异与构建时间，人工确认后触发现有 Workers Builds。版本不同意味着源提交有变化，不保证公开文章本身发生变化。

仍只触发公开站 annouimo-website 的 main 构建，管理端与陈列室服务沿用各自工程发布流程；不把此入口扩张为 Cloudflare 通用控制台。Deploy Hook URL 作为 annouimo-admin 的运行时 Secret，由研究者在 Cloudflare Dashboard 创建、配置。AI 指导配置，随后只核对配置元数据，不读取或记录凭证值，不调用真实 Hook。触发接口复用现有 Access 授权，并约束 POST 来源及目标；GitHub Pages 只模拟操作。没有新增 Worker、Token 数据库、发布历史表或额外部署系统。

实现 [da7a20f](https://github.com/annouimo-web/website/commit/da7a20f)，随后 [ea6d73a](https://github.com/annouimo-web/website/commit/ea6d73a) 根据 Cloudflare API 响应调整构建 ID 和已有构建的判断。请求被接受不等于发布成功，最终以 Cloudflare 构建记录及正式站的实际构建信息为准。用户已确认配置完成，真实生产调用仍未在本轮验收。陈列室定时备份计划仍存在，但无变化不产生 Git 提交，不能仅由仓库无新提交判断是否成功运行；公开 API 的独立生产核验也未完成。

## 四、工程预览与实际验收

研究者发现 GitHub Pages 根入口仍然是重构初期的临时列表。AI 核查源码，提出把它明确为人与 AI 协作中的工程预览入口，而不是第三个正式网站或项目管理系统。

预览首页复用公共标识、布局与入口组件，分为应用预览（公开站、管理端、Reader）和设计预览（公共设计、陈列室交互、Reader Git 面板），展示实际分支与短 SHA，并链接完整构建信息、GitHub Actions 与正式站。Reader 保留快捷入口，因为本阶段频繁使用。设计示例共享导航；已经能在真实管理端预览中模拟的功能，不另建一份独立设计页面。实施见 [f2ee4ce](https://github.com/annouimo-web/website/commit/f2ee4ce)。

正式发布检查在此过程中发现旧浏览器测试的控件定位歧义，以及 Reader 通知浮层挡住操作按钮的真实问题。分别修正测试定位与通知交互；不将所有测试失败都解释成脚本过时，也不为了通过检查而取消场景。此前 [ea6d73a 的完整发布检查](https://github.com/annouimo-web/website/actions/runs/48535736483) 已通过，但不能自动视作后续提交也已通过。

所有 feature 分支与 dev 仍使用同一个 Pages 预览，验收时需要核对实际 revision，不能仅凭访问地址断定正在体验哪个提交。这是快速预览与正式检查分离的代价，也是采用真实界面验收时必须保留的低成本核对步骤。

## 五、匿名限额、凭证风险和缓存的再认识

在准备结束开发时，研究者实际频繁遇到 GitHub 匿名请求限额，提出配置自己的 API key（具体使用个人访问令牌 PAT）或调整读取方式。此前推迟凭证管理的理由是匿名方案足够简单，实际使用已触发重新评估条件。GitHub REST 主要限额通常从匿名每小时 60 次提高到个人认证每小时 5,000 次，认证仍受共享用户额度及次级限流约束。

比较用户自行配置 PAT、服务端代理、OAuth、仅优化匿名请求及仓库压缩包后，保留纯静态直接访问 GitHub 的架构。AI 起初主张默认仅在当前会话保存令牌、允许用户选择持久化。研究者质疑风险是否被放大：Reader 不执行仓库程序，凭证只存在本地，如果令牌只有公开读取权限，实际损失与高权限凭证不可同日而语。

讨论没有将风险简单归零。浏览器中的 Markdown、SVG、链接渲染仍须防止意外脚本执行，同源其他页面的脚本也能访问本地存储；浏览器本地保存不是服务端 Secret 等价物。但在自维护网站、只读用途和最小权限的条件下，接受有限风险换取日常便利，比为此引入代理或反复输入凭证更符合现阶段需要。最终默认持久保存，采用独立本地存储键，提示使用无额外权限、只读公开内容的 Token；不混入偏好、缓存、URL、日志或构建资源，不建设自制加密、OAuth 或私有仓库阅读。Token 仅用于 GitHub API，不自动跟随认证重定向，失效时明确提示。实际使用也要求确认认证不会把私有内容带入公开缓存，因此 Core 对带凭证的未缓存仓库请求重新验证公开性，确认撤销时清理有关缓存并停止读取；这仍不是对所有可能竞态或高权限凭证风险的绝对保证。

研究者同时提供实际缓存使用量 5.02 MiB，并指出重点并不是无限扩大容量，而是提供清除久远缓存的能力。之前 AI 提议自定义容量和命中率统计，后来根据当前使用规模收敛了范围。已有 IndexedDB 缓存记录最后访问时间 touched，默认容量 32 MiB 且具有 LRU 淘汰；无需重新建设数据库。

最终确定默认上限提高到 128 MiB（不是预分配空间），保留容量达到上限时的 LRU；手动按最后访问时间清理 7、30、90、180 天未使用的缓存，事前统计预计释放空间，操作后显示实际结果。依据不是 Git 提交时间，也不是首次缓存时间：半年前的版本如果昨天还在阅读就应保留。清理范围是可重新获取的公开对象，不删除关注、阅读位置、已读基准和 Token；保留当前仓库及全部清理入口。不自动按时间删除，不增加自定义容量和命中率。ETag 与批量行数获取仍按后续真实需要处理。

研究者询问 Core 改动是否需要交给 Codex；核查后认为现有数据结构和请求层足以局部修改，由 ChatGPT 直接完成。两仓库各自建立 feature/reader-access-cache。Core 提供认证、额度、限流退避及时间清理接口，前端负责本地凭证、额度展示和设置；没有 Cloudflare 后端变化。额度耗尽时停止新的网络请求，继续利用已有缓存；额度很低时暂停非必要的自动差异分析。认证切换后可重新尝试读取。

Core 提交 [76eac07](https://github.com/annouimo-web/reader/commit/76eac07c1f41acc34e84288e38e54e3068144661)，其[自动检查](https://github.com/annouimo-web/reader/actions/runs/48542958159)通过。Website 接入 [5d584ee](https://github.com/annouimo-web/website/commit/5d584ee)，浏览器回归 [90391ae](https://github.com/annouimo-web/website/commit/90391ae)覆盖模拟凭证的验证、持久保存和移除，以及真实 IndexedDB 中的年龄清理。原缓存结构未改变。研究者实际反馈显示 Token 认证成功、额度为 4,831/5,000，缓存约 5.05 MiB/128 MiB，30 天旧缓存预计可释放 0 KiB。这个反馈说明认证与现有缓存继续使用的体验已获得实际验证，但不是完整的安全测试或长期容量测量。

## 六、设置布局与公共能力复用

新增访问及缓存功能后，研究者提供两张设置截图：面板已经很长，多个关注所有者及仓库各占一行，Token 的更换输入长期展示，归档复选框又没有使用已经确认的公共设计。

AI 检查发现，曾把仅用于 Reader 的 Switch 样式加入公共 controls.css，又在 Reader 样式中覆盖；缓存时间使用原生 select 而非已有的 AnnSelect。形式上放进 shared 目录不等于实际复用。第一次优化建议把四个区域合并成三个，并将所有者改成标签。研究者指出主要问题不是区域划分，而是列表直接平铺展示。

最终仍保留 GitHub 访问、关注的所有者、仓库显示和缓存四个区域。集合型数据使用紧凑多列布局，按可用宽度横向排列，窄屏恢复单列；每项保留独立的取消关注或可见性图标，长名称可换行，不额外增加卡片背景、边框、标签页或折叠区。Token 的更换表单按需展开，额度和缓存容量减少重复标签、紧凑表达。复用公共 Checkbox、AnnSelect 和按钮，移除多余 Switch 与局部覆盖；公共 Select 增补滚动 dialog 内的菜单边界处理，而不是另建弹窗专用选择器。实现 [751ef1e](https://github.com/annouimo-web/website/commit/751ef1e)，对应[完整发布检查](https://github.com/annouimo-web/website/actions/runs/48549694350)通过。研究者随后明确开发到此为止，不再扩展功能。

这次反馈还检验了此前形成的工作方式：AI 应先核对现有工程能力，不能因为局部需求方便就平行实现；也不能将重复建设的代码移到 shared 后即认为问题解决。布局问题需要辨认信息自身的结构——普通设置项与数量可变的集合不必有相同的展示方式。实际截图比继续抽象讨论控件体系更能暴露问题。

## 七、并行收尾与当前阶段基线

同期 Website 的 feature/gallery-finish 分支还处理了陈列室和公共设计收尾。此处根据最终集成提交与本阶段相关讨论记录，不另行复述未在本对话中逐项审核的实现过程：

- 管理端减少低价值的日常整理入口，增加作品列表排序；公开陈列室按近期经历分组、响应式多列且首页限定展示数量，超出部分进入分类页。方向是日常只保留必要操作，集中维护由既有维护机制承担。
- 排查真实公开站与模拟预览的 Collection UI、Markdown 等共用能力，不维持两套平行渲染；统一页面宽度、预览返回入口及软件栏目产品链接语义。相关提交 [7060475](https://github.com/annouimo-web/website/commit/7060475)、[95cb122](https://github.com/annouimo-web/website/commit/95cb122)、[134388c](https://github.com/annouimo-web/website/commit/134388c)、[6781086](https://github.com/annouimo-web/website/commit/6781086)、[72bbe66](https://github.com/annouimo-web/website/commit/72bbe66)。

本次整理时重新读取 GitHub 分支、PR、依赖与工作流，而非沿用对话中早些时候的状态：

| 对象 | 实际状态 |
| --- | --- |
| Reader Core | main、dev 和 feature/reader-access-cache 均为 76eac07；Core 检查通过 |
| Website Reader 功能分支 | 751ef1e；[PR #14](https://github.com/annouimo-web/website/pull/14) 已合入 dev，功能分支预览和完整检查通过 |
| Website 集成 | [be88289](https://github.com/annouimo-web/website/commit/be88289) 汇合 Gallery 与 Reader 收尾；dev 最新 [b5f42db](https://github.com/annouimo-web/website/commit/b5f42db7bb9a3f9cf2cfd92287921097d696953f)，固定 Core 依赖 76eac07 |
| Website 预览 | [最新预览工作流](https://github.com/annouimo-web/website/actions/runs/48551383444) 成功；实际访问仍应核对 revision.txt |
| Website 生产 | main 仍为 556861d；PR #13 为未合并草稿；尚未正式部署本轮 Website |

最新集成提交的[正式发布检查](https://github.com/annouimo-web/website/actions/runs/48551399901)失败。已核对日志：单元测试、静态构建、入口及 Writing/RSS 断言、Gallery 浏览器工作流通过；随后 Reader 浏览器测试等待软件入口中“Annouimo Web：阅读组织源码”的旧链接名称超时。这与并行修改的软件产品入口有关，需核对当前链接语义与测试预期后修正，不应直接假定只是测试问题或删除验证。后续生产目标构建和 Reader 生产边界检查在该次运行中被跳过。虽然 Reader 单独功能分支此前全绿，最新集成候选尚未满足正式发布条件。

正式发布前只需完成必要的集成验证与人工批准，不重新开启功能设计：核对实际软件入口并恢复集成回归；确认 Core 固定引用、公开与管理端生产边界；更新已过时的现行架构总纲（尤其是匿名/PAT、注释阅读、软件研究栏目集成、公开站手动部署），不要改写历史总结；按既定流程发布后实际验收管理端 Hook、公开站 build-info.json 和陈列室公开 API/备份状态。旧 D1 清理仍需单独批准。曾提出 v0.1.0 发布标签，仅是建议，当前 package.json 仍为 0.0.0，未据此建立版本管理制度。

入口：[组织架构总纲](../docs/architecture.md)、[Website 源码](https://github.com/annouimo-web/website/tree/b5f42db7bb9a3f9cf2cfd92287921097d696953f)、[工程预览](https://annouimo-web.github.io/website/)、[Reader](https://annouimo-web.github.io/website/public/software/reader/)、[部署预览](https://annouimo-web.github.io/website/admin/deployment/)、[预览版本](https://annouimo-web.github.io/website/revision.txt)。阶段总结本身只新增研究记录，未修改程序、生产配置或发布状态。

## 八、阶段认识

本轮不是再为 Reader 建立一种理想的工程管理方法，而是让它进入实际使用，从阅读、版本变化、配置和缓存中发现具体问题。人的阅读价值不同于机器运行的重要性；已经被语义树呈现的信息无需再次突出其原始配置；凭证风险应按实际权限和使用收益评估，缓存维护应保留有价值的长期积累而非一律清除；发布能力应按真实工程职责定义，不因最初需求来自 Writing 就变成写作专属功能。前端也不需要把所有设置当作同形列表，公共能力的价值在于真实调用而不是目录命名。

这些认识延续了上一阶段的协作收敛：让真实工程与实际使用成为判断依据，保留重要的设计理由，减少平行实现和低价值的管理成本。研究者确认足够可用时就应停止功能开发；后续是必要验证和发布，不以追求形式上的完整性为由继续添加功能。
