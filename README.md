### Hi, I'm Yi Han 👋

**Agent engineer building long-running LLM agents — tools, memory, permissions and scheduling.**<br>
MS CS @ Northeastern University (Vancouver) · Open to full-time and co-op roles in Canada.

[中文](./README.zh.md)

---

#### 🛠 Open source: contributing to three agent-engineering projects

| Project | What it is | My PRs (under review) |
|---|---|---|
| [**AgentGuide**](https://github.com/adongwanai/AgentGuide) · 12k★ | A Chinese guide to building AI agents: harness, context engineering, RAG, MCP, agentic RL | [All my PRs](https://github.com/adongwanai/AgentGuide/pulls?q=is%3Apr+author%3Ahanyi-0918): [made a tool-calling RL environment return errors instead of crashing the rollout on bad arguments or invalid JSON](https://github.com/adongwanai/AgentGuide/pull/185); restored 16 broken doc images and added a check so it can't happen again ([#192](https://github.com/adongwanai/AgentGuide/pull/192)); fixed dead links and anchors, with a verification log ([#184](https://github.com/adongwanai/AgentGuide/pull/184), [#191](https://github.com/adongwanai/AgentGuide/pull/191)) |
| [**learn-workbuddy**](https://github.com/adongwanai/learn-workbuddy) · 600★ | A 24-chapter Python course that rebuilds a desktop AI-assistant harness: agent loop, tools, memory, sandbox audit | [All my PRs](https://github.com/adongwanai/learn-workbuddy/pulls?q=is%3Apr+author%3Ahanyi-0918): [made the bash tool decode output as UTF-8, so bad bytes no longer break the agent loop](https://github.com/adongwanai/learn-workbuddy/pull/116); made the audit log, transcripts and memory files read and write UTF-8 ([#117](https://github.com/adongwanai/learn-workbuddy/pull/117), [#118](https://github.com/adongwanai/learn-workbuddy/pull/118)) |
| [**adong-media-desk**](https://github.com/adongwanai/adong-media-desk) | A local content studio with a native writing agent, from idea to articles and videos | [All my PRs](https://github.com/adongwanai/adong-media-desk/pulls?q=is%3Apr+author%3Ahanyi-0918): [kept the task ID when polling fails, so a post is never published twice](https://github.com/adongwanai/adong-media-desk/pull/4); added unit tests and i18n regression tests ([#2](https://github.com/adongwanai/adong-media-desk/pull/2), [#7](https://github.com/adongwanai/adong-media-desk/pull/7)); made the tests pass in any time zone ([#5](https://github.com/adongwanai/adong-media-desk/pull/5)) |

#### 🤖 Also building

- **A long-running personal agent** on Claude Code: 30+ tools (skills), recurring scheduled jobs that run unattended, long-term memory, and permission guardrails (plan first, confirm side effects, keep secrets out of the agent). Its nightly jobs clean and deduplicate about 5 TB of data across several storage sources.
- **Financial agent research.** How an LLM agent decides what to do when news and technical signals point opposite ways. Manuscript in preparation.

#### 🎓 Course projects

- **Photo2Spot** · CS5330 Computer Vision, team project: finds which campus photo spot a picture was taken at, guides the camera to re-take a reference shot, and plans a walking route. I built the LLM agent layer and its MCP server.
- **Cost-Sensitive AI Tutoring** · CS7980 Capstone: cost-sensitive modeling of when a learner needs help from an AI tutor. I built the help-need modeling pipeline, the out-of-fold evaluation and the stress tests.

#### 🧪 Side projects

- [**tabletennis**](https://github.com/hanyi-0918/tabletennis): head-to-head stats for table-tennis players. React + FastAPI, or Supabase on Cloudflare Pages.
- [**financial-model-training**](https://github.com/hanyi-0918/financial-model-training): trained a small LLM end to end with [MiniMind](https://github.com/jingyaogong/minimind) (pretrain → SFT → DPO → LoRA), with a fixed evaluation set to compare the stages.

#### Tech

Python · JavaScript · SQL · React · FastAPI · PyTorch · PostgreSQL / Supabase · Docker · GitHub Actions · MCP · RAG · Claude Code

#### Contact

[Portfolio](https://hanyi-0918.github.io) · han.yi5@northeastern.edu
