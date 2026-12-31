# AI Work OS

一套可复制的中文工作规则，供 ChatGPT、dot 和 Codex 协作。适合经常需要换对话、换工具、交接文件的人。可以只用一个助手，也可以在已有工作台中选用其中一部分。

**V2.0 Beta 2**　常规工作默认继续，模型选择只作提醒。需要额外费用、现有能力无法可靠完成或你要求事前确认时，暂停受影响的步骤。发布、授权、删改原件等操作继续遵守各自的权限边界。

## 先试一次，约三分钟

1. 打开[模拟交接](examples/试用.md)，把其中的虚构任务和测试指令一起复制给助手。
2. 看它能否找到正确的工作稿，识别还没获批的事项，并区分已完成和待确认。
3. 用同一任务再问“继续”，检查它有没有把上一次的审阅变成执行。

试用无须提供账号、真实文件或云盘权限。

## 选择适合自己的用法

| 目标 | 从这里开始 |
|---|---|
| 只想复制指令 | [用户偏好、全局规则、三端指令和四类项目](templates/指令.md) |
| 想自己管理任务 | [空白任务表](templates/tasks.csv)、[交接单](templates/交接.md) |
| 对比五个工作日的效果 | [观察与复盘](templates/复盘.md) |
| 查看技能及部署方法 | [技能入口](skills/ai-work-os/SKILL.md)、[部署规范](skills/ai-work-os/references/deployment.md) |
| 在自有环境部署 | 下载仓库 ZIP，审阅内容后使用[部署指令](一键部署指令.txt) |

从已有版本升级时先备份原配置。只替换选定的规则，既有任务编号、成果、审批记录和共享范围都保留。旧版见仓库历史。

## 一条任务如何接续

任务表保存当前行动。交接单记录每次变化、来源和上一版。成果原件说明实际内容。审批记录决定可以发布或交付的范围。四者有差异时，先标明哪一项受影响，再推进可以独立完成的部分。

仓库提供文档、空白表和技能说明。连接、跨设备写回和自动化能力依赖使用者自己的环境。不会因为下载文件就创建服务或获得其他账户权限。个人副本请放在自己的私有目录。发起公开反馈前，请去掉身份、内部数字、真实链接、原始对话及凭据。

## English

Try the fictional handoff first. Add only the instructions that fit your environment. The templates use your own storage and require no credentials for the demo. Check access, version history and approvals before writing. This repository contains no running background service.
