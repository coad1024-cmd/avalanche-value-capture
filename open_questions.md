# Open environment questions

## Decisions about how the agents work together

1. **Where should the project live?** We can keep using this folder, add Git here to track changes, or use a separate repository. Decide which existing files belong in the project, who owns it, and who can see it. If both agents edit files, they can take turns, work in separate Git working copies, or exchange files through a handoff folder.
2. **What should both agents read before they start?** A project-level `AGENTS.md` can hold shared instructions. Skills can live in the project too. Decide which personal skills are worth bringing in and which instructions take priority if project and personal instructions overlap. A shared context document or short pointers for each agent are also options.
3. **Do the agents need to remember earlier runs?** When we automate, we can start fresh for each task, resume an earlier conversation, or keep a session open. We can decide once we know whether the first workflow needs to pause, resume, or report progress while it runs.
4. **Do both agents need the same tools?** Codex has NotebookLM and Context7 configured. AGY's tool list does not include them. One agent can do a search and hand the other its sources and notes. We can decide later whether automated literature searches need a dedicated arXiv connection or whether built-in search and saved search records are enough.
5. **What can each agent access or change?** Decide which project files, nearby repositories, and online services each agent can read or write to. Apply the same rules to logs and saved outputs. If agents will run unattended, decide how they sign in and which actions require approval.

## Checks to run when we use these features

- **Project instructions and skills.** Both agents found a test `AGENTS.md` outside Git, and AGY found one inside Git and ran a test skill. Still to check are Codex skill invocation and which instructions or skills each agent picks up from subfolders under normal settings.
- **Access rules.** Test what each agent can actually read, write, and connect to. Check read-only and write modes separately for the integrations we choose.
- **Automation.** Check that the output follows the expected format and that callers can detect failures, handle timeouts, and cancel a run. If we choose Codex App Server or AGY ACP for longer-lived sessions, test that connections work.
- **Research files.** Decide which outputs belong in Git, a shared folder, or separate storage. Agree on how to name, review, and keep them, and how to record their sources.
- **First workload.** The scientific packages tested on December 14 imported successfully. When we pick the first workload, test whether it fits available memory and disk and can run again in the same environment. Check containers and native dependencies if the workload uses them.
