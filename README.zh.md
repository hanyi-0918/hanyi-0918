### 你好，我是韩仪 👋

**做长期运行 LLM Agent 的 Agent 工程师（工具、记忆、权限、调度）**<br>
美国东北大学温哥华校区 CS 硕士 · 在加拿大找全职和 co-op

[English](./README.md)

---

#### 🛠 开源贡献：三个 Agent 工程项目

| 项目 | 简介 | 我的 PR（审核中） |
|---|---|---|
| [**AgentGuide**](https://github.com/adongwanai/AgentGuide) · 1.2 万★ | 中文 AI Agent 开发指南：Harness、上下文工程、RAG、MCP、Agentic RL | [全部 PR](https://github.com/adongwanai/AgentGuide/pulls?q=is%3Apr+author%3Ahanyi-0918)：[工具调用 RL 环境遇到参数错误或 JSON 不合法时返回错误，不再中断整条 rollout](https://github.com/adongwanai/AgentGuide/pull/185)；恢复 16 张失效的文档图片，并加检查防止再引用失效图片（[#192](https://github.com/adongwanai/AgentGuide/pull/192)）；修失效链接和锚点，并附核验记录（[#184](https://github.com/adongwanai/AgentGuide/pull/184)、[#191](https://github.com/adongwanai/AgentGuide/pull/191)） |
| [**learn-workbuddy**](https://github.com/adongwanai/learn-workbuddy) · 600★ | 24 章 Python 教程，从 0 复刻桌面 AI 助手 Harness：agent loop、工具、记忆、沙盒审计 | [全部 PR](https://github.com/adongwanai/learn-workbuddy/pulls?q=is%3Apr+author%3Ahanyi-0918)：[bash 工具按 UTF-8 解码并替换坏字节，不再冲出 agent loop](https://github.com/adongwanai/learn-workbuddy/pull/116)；审计日志、对话记录、记忆文件统一按 UTF-8 读写（[#117](https://github.com/adongwanai/learn-workbuddy/pull/117)、[#118](https://github.com/adongwanai/learn-workbuddy/pull/118)） |
| [**adong-media-desk**](https://github.com/adongwanai/adong-media-desk) | 本地个人 IP 创作工作台，带原生写稿 Agent，从想法到图文和视频 | [全部 PR](https://github.com/adongwanai/adong-media-desk/pulls?q=is%3Apr+author%3Ahanyi-0918)：[轮询出错时保留任务 ID，避免重复发布](https://github.com/adongwanai/adong-media-desk/pull/4)；补单元测试和 i18n 回归测试（[#2](https://github.com/adongwanai/adong-media-desk/pull/2)、[#7](https://github.com/adongwanai/adong-media-desk/pull/7)）；固定测试时区，任何时区都能跑通测试（[#5](https://github.com/adongwanai/adong-media-desk/pull/5)） |

#### 🤖 还在做

- **长期运行的个人 Agent**：基于 Claude Code，30 多个工具（skill），多个无人值守的周期性定时任务，有长期记忆和权限红线（先出计划、有副作用先确认、密钥不经过 Agent）。夜里的任务负责清洗和去重分布在几个存储源上的约 5 TB 数据。
- **金融 Agent 研究**：新闻信号和技术面信号互相矛盾时，LLM Agent 怎么做决定。论文准备中。

#### 🎓 课程项目

- **Photo2Spot** · CS5330 计算机视觉，小组项目：认出照片是在校园哪个机位拍的，指导怎么移动相机复刻参考照，再规划步行路线。我负责 LLM Agent 层和它的 MCP server。
- **Cost-Sensitive AI Tutoring** · CS7980 Capstone：在成本约束下，预测学习者什么时候需要 AI 助教的帮助。我负责求助需求建模流水线、out-of-fold 评估和压力测试。

#### 🧪 业余项目

- [**tabletennis**](https://github.com/hanyi-0918/tabletennis)：乒乓球运动员交手记录。React + FastAPI，也能用 Supabase + Cloudflare Pages 部署。
- [**financial-model-training**](https://github.com/hanyi-0918/financial-model-training)：基于 [MiniMind](https://github.com/jingyaogong/minimind) 从头训练一个小语言模型（pretrain → SFT → DPO → LoRA），用固定评测集对比各阶段效果。

#### 技术栈

Python · JavaScript · SQL · React · FastAPI · PyTorch · PostgreSQL / Supabase · Docker · GitHub Actions · MCP · RAG · Claude Code

#### 联系方式

[作品集](https://hanyi-0918.github.io) · han.yi5@northeastern.edu
