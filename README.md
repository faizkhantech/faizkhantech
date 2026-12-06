<p align="center">
  <img src="assets/banner.svg" alt="Faiz Khan: Software Engineer building and evaluating AI agents" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/faiz-khan-36b44a323"><img src="https://img.shields.io/badge/LinkedIn-Faiz_Khan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:faizkhan26january@gmail.com"><img src="https://img.shields.io/badge/Email-faizkhan26january%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/faizkhantech/mcp-tool-server"><img src="https://img.shields.io/badge/Open_source-mcp--tool--server-24292F?style=flat-square&logo=github" alt="mcp-tool-server" /></a>
  <a href="https://github.com/faizkhantech/ai-agent"><img src="https://img.shields.io/badge/Open_source-ai--agent-24292F?style=flat-square&logo=github" alt="ai-agent" /></a>
</p>

I'm a software engineer at **Ethara AI**. I work on the part of AI that answers a simple question:
*did the agent actually solve the task?* That means building the environments agents run in, recording
what they do step by step, and scoring the result with tests instead of impressions.

---

### What I work on

| | |
| --- | --- |
| **Agent benchmarks** | Turning real software and security problems into reproducible tasks that run inside Docker, with automated checks that decide pass or fail. |
| **Evaluation harnesses** | Running agents in containers, collecting their full trajectories, and scoring them with tests and verifiers. |
| **Trajectories for post-training** | Building agent trajectories on [Multi-SWE-bench](https://github.com/multi-swe-bench/multi-swe-bench) (real GitHub issues in Java, TypeScript, Go, Rust, C and C++) that were used to train and fine-tune models. |
| **Human data & rubrics** | Producing and reviewing training data for frontier labs (Handshake AI, Project Dynamo). Passed the Handshake Academy rubric-based evaluation assessment. |

**Timeline:** LLM Post-Training Intern at Ethara AI (Jan to Jun 2026), then converted to full-time Software Engineer (Jul 2026 to now).

---

### Open source

| Project | What it is | |
| --- | --- | --- |
| [**mcp-tool-server**](https://github.com/faizkhantech/mcp-tool-server) | A Model Context Protocol server that gives agents 8 sandboxed, read-only tools: files, CSV/JSON/JSONL queries (handy for eval results), a safe calculator, allowlisted HTTP, read-only SQLite and git info. | 133 tests · CI |
| [**ai-agent**](https://github.com/faizkhantech/ai-agent) | An agent with an explicit plan → tool call → observe loop. Plugs in any MCP server, logs every step as a JSONL trajectory, and ships a small eval harness that reports a pass rate. | 81 tests · CI |
| [**the-agentic-ai-space**](https://github.com/faizkhantech/the-agentic-ai-space) | My personal command centre: agents draft LinkedIn posts, email replies, GitHub changes and job applications, and nothing goes out until I approve it on the dashboard. Next.js + FastAPI. | Live · daily use |

The two are designed to be used together:

<p align="center"><img src="assets/flow.svg" alt="ai-agent uses mcp-tool-server over MCP; trajectories are scored by the eval harness" width="100%" /></p>

---

### How I approach evaluation

- **Keep every step.** A wrong final answer usually starts going wrong many steps earlier. If the
  trajectory isn't logged, the failure can't be explained, only counted.
- **Reproducible before clever.** A task that behaves differently between runs produces scores you
  can't trust, so the container and the setup come first.
- **Tests when possible, rubrics when not.** And the rubric gets written before reading the outputs,
  not after.
- **Least privilege for agent tools.** Read-only by default, sandboxed paths and allowlisted hosts.
  An agent should only be able to touch what the task needs.

---

### Toolbox

**Languages:** Python · Java · JavaScript · SQL<br/>
**AI & agents:** LLM post-training data (SFT, RL environments) · agent trajectories · benchmark evaluation · MCP · tool-use agents · prompt engineering<br/>
**Engineering:** Docker · Git & GitHub Actions · pytest · FastAPI · Linux<br/>
**Currently learning:** DevOps: CI/CD, containers in production, infrastructure as code

---

### Also

- 🚀 **NASA Space Apps Challenge:** team selected in the Top 30 across India
- 🧩 200+ LeetCode problems solved
- 🎓 B.Tech, Computer Science & Engineering, NIET Greater Noida (2022–26), CGPA 8.58

<sub>Earlier projects, kept for history: a FastAPI secure file-sharing service with JWT roles, a team task manager, and a real-time chat app.</sub>
