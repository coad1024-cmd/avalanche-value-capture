# Research environment and capability audit

Audit started 2026-12-12 and was refreshed 2026-12-14. Workspace `/home/hash/Hub/Projects/avalanche-value-capture`. The directory has no Git root or on-disk project instructions or skills. It contained `blockchain-value-research.md` before the audit. `~/Hub/GEMINI.md` is the workspace map, outside this project's directory. A fresh invocation discovers instructions independently of this conversation.

## Local compute

| Item | Observed |
|---|---|
| OS and CPU | Fedora Asahi Remix 43, Linux 7.1.13, AArch64, 16 KiB pages, eight logical CPUs |
| Memory and disk | 7.3 GiB RAM, about 1.4 GiB available at the December 14 inspection, 15 GiB swap, about 16 GiB disk free on the workspace filesystem |
| Runtimes | Python 3.13.12 from Miniforge, Node.js 22.23.4, uv 0.11.27, Git 2.56.0 |
| Utilities | Bash, gh, rg, jq, npm/npx, tmux, nc, Bubblewrap, SysML CLI and NotebookLM CLI |
| Containers | Docker 29.9.0 and Podman 5.8.4 binaries. Daemon, image and container compatibility were outside the probe. |
| Scientific Python | NumPy, pandas, Polars, PyArrow, DuckDB, SciPy, statsmodels, Matplotlib, NetworkX, JAX, cadCAD, radCAD and pytest are installed in the active interpreter. Versions are in the inventory. |

Local headroom is limited for concurrent heavy jobs. Native wheels and container images should be checked on AArch64 with 16 KiB pages once workloads are chosen. PyMC and JupyterLab were absent from the active Python environment. The DuckDB CLI, system SQLite CLI, R, Julia and Pandoc were absent from PATH. Python DuckDB is installed. The listed gaps are optional until a task requires them. The December 14 probe imported the scientific stack listed above successfully in individual Python processes. Workload and container compatibility remain open.

## Agents and integrations

| Surface | Observed capabilities |
|---|---|
| Local Codex | `~/.local/bin/codex`, version 0.177.4. Interactive CLI, headless exec, resume and App Server. The December 12 login check reported ChatGPT login. The December 14 `codex mcp list` showed NotebookLM, Headroom and REA via stdio and Context7 via HTTP. Local stdio launchers resolved in the December 12 audit. |
| Local AGY | `~/.local/bin/agy`, Antigravity CLI 1.5.30. Interactive CLI, headless print, conversation resume and ACP server. The December 14 listing showed github-mcp-server, headroom, hf-hub and rea. Plugin listing showed chrome-devtools-plugin, firebase, google-antigravity-sdk, modern-web-guidance-plugin, quota-monitor and science. The agent listing surfaced firestore-rules-author. |
| Codex in this conversation | Shell, filesystem and patching, web and arXiv literature search, image tools, subagents and app connectors. Callable MCP namespaces include NotebookLM, Context7, Headroom and REA. Context7 was exercised during the audit. Available app tooling includes GitHub, ChatGPT Space, document control, automations, Sites, video and plugin management. |
| Other local surfaces | Gemini CLI 0.47.0 is a separate executable. Gemini settings and Antigravity app configs list additional servers, including NotebookLM and Context7 in Gemini settings. AGY's effective MCP list supplies the evidence for its CLI. |
| External accounts | Local gh authentication status succeeded. Workspace helper files exist for Telegram, Discord, Slack, HackMD, inbox and Twitter/X. Their authentication and send/read permissions were outside the probe. GitHub MCP, gh and ChatGPT GitHub are separate access routes. |

Configured or enabled means listed by a client or found in its config. Individual connector calls, server initialization, account permissions and quota can differ by agent and mode. Dedicated arXiv MCP was absent from the audited Codex/AGY lists. Codex in this conversation has an arXiv full-text literature tool, whose availability should be checked separately for local exec. The machine inventory includes the two active MCP lists and skill roots. [Antigravity customization discovery](https://antigravity.google/docs/customization-discovery/?tab=cli)

## Shared instructions, skills and artifacts

- **Instructions.** A root `AGENTS.md` is a documented common filename. Both agents can start at the same directory and read a shared file. Codex also has personal `~/.codex/AGENTS.md`; AGY has `~/.gemini/GEMINI.md` and supports repository `GEMINI.md` and `.agents/rules/`. An explicit prompt pointing at shared instructions is an alternative when automatic discovery or precedence matters. A shared canonical file with thin client-specific pointers is another option when per-client requirements diverge. [Codex instruction discovery source](https://github.com/openai/codex/blob/main/codex-rs/core/src/agents_md.rs) · [Antigravity rules](https://antigravity.google/docs/rules/)
- **Skills.** Both document `.agents/skills/<name>/SKILL.md`. Project-local, reviewed skills are portable if they use relative resources and declare dependencies. Explicit reads of shared Markdown provide an alternative to skill invocation. Home skill trees vary across clients and can shadow repo skills. Copying selected workflows, linking to a local catalog, and using project manifests have different portability and precedence costs. [Codex skills](https://learn.chatgpt.com/docs/build-skills) · [Antigravity customization discovery](https://antigravity.google/docs/customization-discovery/?tab=cli)
- **Artifacts.** Both local processes can be pointed at the same working directory. Shared Markdown, JSON and data files provide a handoff without shared conversation state. A single working tree supports sequential editing. Git branches or worktrees offer parallel isolation and review once a repo exists. Large or access-limited artifacts can live in a separate store with committed manifests or references. Simultaneous edits, visibility, publishing and retention remain choices. Sibling repository directories are visible to the audit shell, but each agent's permitted paths depend on its own runtime.

## Programmatic invocation

These are the installed CLI entry points. Run from the intended workspace or supply Codex's `-C` explicitly. This directory has no Git root, so the Codex example uses `--skip-git-repo-check`. The refresh exercised that flag in a temporary directory outside Git. [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode) · [Antigravity headless mode](https://antigravity.google/docs/cli/headless/)

```bash
codex -a never exec --skip-git-repo-check --sandbox read-only --ephemeral --json "Read-only task"
agy --sandbox --mode plan --print-timeout 30s --output-format json -p "Read-only task"
```

| Option | Trade-off and evidence |
|---|---|
| Short-lived CLI calls | Codex `--json` emits JSONL events and `--output-schema` targets final output. AGY `--output-format json` returns a JSON object and `--json-schema` constrains the result. Use the exit status and parse stdout separately from diagnostics. Local help documents flags. |
| Streaming and resume | Codex supports JSONL and `exec resume`. AGY advertises stream-json input/output and conversation IDs. Both have separate session stores. Streaming, resume and recovery were outside the smoke probe. |
| Stateful protocol | Codex App Server exposes its own protocol over stdio, Unix socket or WebSocket. AGY exposes ACP over stdio JSON-RPC. The local help identifies both. They need distinct clients or adapters and their handshakes were outside the smoke probe. |
| Vendor SDKs or remote modes | SDKs and hosted agent modes are additional options if identity, networking and deployment warrant them. Local resource access and project discovery would need separate verification. No remote execution mode was exercised. |

Do not infer equivalent containment from the CLI flags. The audit checked read-only prompting and response output. Filesystem and network enforcement, MCP access per mode and unattended prompt behavior need dedicated probes before automation. [Codex exec source](https://github.com/openai/codex/blob/main/codex-rs/exec/src/cli.rs) · [Codex App Server](https://learn.chatgpt.com/docs/app-server) · [Antigravity headless mode](https://antigravity.google/docs/cli/headless/)

## December 12 smoke probes

- **Codex** returned the scratch root's instruction marker with exit status 0 and four parseable JSONL events. The probe used a temporary Git repository, an ephemeral session, read-only sandbox mode, and disabled user configuration. The initial invocation placed approval policy after the subcommand and exited at argument parsing. Moving `-a never` before `exec` succeeded.
- **AGY** returned the same instruction marker with exit status 0 and one parseable JSON object. A separate `/audit-sample` invocation returned the marker declared in the temporary repo skill. Codex skill invocation remains documented only.
- Probes used arbitrary markers and separate scratch files. No project skill, instruction file, Git repository or harness was created. No token or raw configuration was copied into the audit. The CLI clients may retain their ordinary operational metadata.

## December 14 smoke probes

- Codex 0.177.4 discovered a scratch `AGENTS.md` outside Git and returned its marker with exit status 0 and four parseable JSONL events. The probe disabled user configuration and used a read-only, ephemeral session.
- AGY 1.5.30 discovered a scratch `AGENTS.md` both inside a temporary Git repository and in a separate directory outside Git. Each run returned its marker with exit status 0 and one parseable JSON object. Both probes used sandbox and plan mode.
- Context7 returned documentation for both CLI entry points in this conversation. The local MCP lists still give configuration evidence only. Per-agent MCP permissions, advanced session behavior and sandbox enforcement remain open.
