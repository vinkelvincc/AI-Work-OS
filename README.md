# AI Work OS V2.0 Beta 1

个人 AI 协同工作系统 | Portable AI Workspace OS

AI Work OS 是一套可迁移的 AI 工作协议与技能源文件，旨在减少重复工作、保护模型额度、统一任务管理，并让 ChatGPT、Dot 和支持技能的环境共享工作流程。

## 核心功能
- 双向模型分流：简单任务优先 Instant；确认高级模型且任务简单时先提示降档；复杂阶段结束提醒复位。
- 独立数据中心：使用自己的 Google Drive，按需创建业务目录。
- 任务总表与动态总控：唯一任务编号、状态、成果链接、下一步、异常检查。
- 六项技能：任务分流、任务交接、深度检索、电商分析、商业报告、技术开发。
- 跨对话恢复与交接：按任务编号恢复，避免重复执行。
- 权限保护：未经确认不购买额度、不调用收费 API、不创建定时任务、不外发资料。

## 快速部署
1. 点击本仓库 Code → Download ZIP，解压。
2. 在自己的 ChatGPT 新对话中上传 [SKILL.md](skills/ai-work-os/SKILL.md) 与 [deployment.md](skills/ai-work-os/references/deployment.md)。
3. 复制 [一键部署指令](一键部署指令.txt) 并发送。
4. 按提示连接自己的 Google Drive，确认必要权限；手动完成无法自动设置的客户端配置。
5. 核对实际创建的文件链接、任务表和验收结果。

支持技能的环境可按其官方安装方式导入整个 skills/ai-work-os 目录；本项目不假定通用安装路径。

## 快捷口令
| 口令 | 功能 |
|---|---|
| 总控 | 查看待办及异常 |
| 新任务 | 查重并登记 |
| 继续 | 恢复指定任务 |
| 交接 | 保存成果与下一步 |
| 归档 | 标记归档，保留原始资料 |

## Beta 限制
本项目是部署协议和技能源文件，不是后台服务或全自动安装程序。云端读写、Projects、Dot 和原生技能安装取决于目标账户能力；模型档位识别及额度节省不能保证，客户端级零消耗拦截不受支持。尚未完成独立账户安装验收。不要上传密钥或私人任务记录。部署包免费下载，平台订阅和使用费用另计。

## English
AI Work OS is a portable workflow specification and skill source package for model routing, quota protection, task tracking, reusable workflows and handoffs. Download the repository ZIP via Code → Download ZIP, extract it, upload SKILL.md and deployment.md to a new ChatGPT conversation, and ask it to install AI Work OS V2.0 Beta 1 using your own authorized storage. Verify actual created resources and manually configure unsupported client settings. No paid API calls, scheduled tasks or external sharing without approval. This beta is not a verified native installer or a background service. Model detection, quota savings and cross-account deployment remain unverified.

## Feedback
请通过 Issues 反馈安装环境、失败步骤、验收结果及改进建议。请勿提交个人数据、密钥或私有云端链接。
