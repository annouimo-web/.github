# 陈列室集中维护入口的整理

2026-12-19

由 ChatGPT（GPT-6.2）根据当日协作对话、仓库实际修改及 GitHub Actions、Cloudflare 构建与部署结果整理。

## 问题与取舍

正式使用陈列室时，AI 虽能生成声明式 JSON 修改方案，却需要在每次新对话中重新寻找现行规则、类型定义和备份仓库。此次对话开始时，AI 误用旧建设记录，后通过实际文件目录才定位正式契约。问题不在于维护能力不足，而在于缺少低成本、明确的上下文入口。

AI 最初建议在公开网站发布独立 Markdown 指南。研究者指出维护属于管理员功能，不应增加公开页面；直接在管理端复制 GitHub 维护约定链接即可。由此收敛为 Gallery 内的单一入口与 Website 内的一个按钮，不建设自动文档生成、专用 AI 接口或额外数据读取机制。结合通用协作方法，操作约定集中，但字段、协议和校验仍以真实源码为权威来源，避免重复维护。

## 实施与验证

- Gallery [维护约定](https://github.com/annouimo-web/gallery/blob/main/docs/maintenance.md) 归纳数据读取、业务规则、方案与交付路径，更新项目入口、设计与维护交接的引用；[提交](https://github.com/annouimo-web/gallery/commit/fa7571989c4d068c4919f29c76f935209a8299db) 已进入 main 与 dev，文档读回一致。
- Website 在既有维护页标题右侧增加复制链接入口，使用共享 quiet 按钮、紧凑控件和原有维护行布局，只补窄屏换行与标题行间距；复制失败显示可手动复制的链接。没有增加公开路由或改动后端、数据。
- [Website 发布 PR](https://github.com/annouimo-web/website/pull/28) 的 [正式发布检查](https://github.com/annouimo-web/website/actions/runs/50418355125) 成功，包含浏览器集成、复制成功与失败回退、窄屏及原有维护场景的回归验证；[预览](https://github.com/annouimo-web/website/actions/runs/50418339055) 部署成功。研究者已授权直接发布，合并后恢复因自动删除而消失的长期 dev 分支，使其与 main 同步。
- Cloudflare 按既有 main 构建机制完成公开站和管理端生产构建，均对应 [正式提交](https://github.com/annouimo-web/website/commit/08100e9ddcbbf36af08ba01f2ff2a0dfb66d1d89)，两者新版本均承担 100% 流量。未登录生产私人页面逐项手动复验，未操作生产业务数据。

后续直接复制维护约定链接并提出任务；真正维护时固定读取已确认的私有备份提交。保留现有人工审核和备份边界，不另建设施。
