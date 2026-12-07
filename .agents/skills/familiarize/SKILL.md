---
name: familiarize
description: Use at the very start of a session to familiarize yourself with this repository before proceeding with actual work.
argument-hint: "<low|docs|skim|surface> [task to prepare for]"
---

# Familiarize

Orient yourself to this repository at one of two depth tiers, then keep the session title aligned with active work instead of leaving a generic familiarization label. Default tier is docs level.

## Workflow

1. **Orient at the selected tier.** Match the tier the user named, or infer it from the request (`Low / docs` by default). Follow the tier rules and stopping boundaries below.
2. **Replace the familiarization title on the first real task.** Rename the session to match the first real task as soon as the user gives one, whether included with `/familiarize` or sent in a later prompt. A scoped familiarization alone does not count as a task.
3. **Roll the session title forward.** When a task finishes and a new one starts, or when the user asks to update the title, rename the session to `<previous> -> <current>`, keeping at most the latest two tasks and dropping older ones.

## Session renaming

Use whatever programmatic session or thread rename capability the active runtime exposes:

- **Native rename tool, skill, or API.** Call the active runtime's rename mechanism directly, such as a built-in tool, MCP tool, CLI command, or local conversation API. Examples:
  - Antigravity: `conversations` skill (`ConversationService/UpdateConversation` on `$ANTIGRAVITY_CONVERSATION_ID` with `annotations.title`).
  - Codex: `mcp__codex_app__set_thread_title({ title })` (omit `threadId` to rename the current thread).
- **Unsupported runtimes.** Skip renaming quietly. Never use ad-hoc workarounds, invent commands, or ask the user to rename the session manually.

## Tiers

### Low / docs

Read agent guidelines and project documentation only. No codebase exploration.

- `.agents/AGENTS.md`
- `.agents/skills/unslop/SKILL.md`
- `README.md` (if present)

Do not read source files, manifests, config files, or directory trees.

### Skim / surface

Read guidelines (everything in Low) plus a surface-level pass over the codebase. No deep dives.

- Walk the root directory and one level into code, package, tool, or test directories to map pages, runtime targets, and subsystems. Skip asset, archive, fixture, build, and vendor trees.
- Read project manifests and build, deploy, or test configs at the root and subproject roots when present. Skip secret, token, and credential files.
- Skim top-level pages, entry points, shared configuration or scripts, and integration points noted in Low-tier docs. Stop before opening individual feature or upstream modules or standalone app and subproject source files, and do not trace call chains or inline logic.

Do not use subagents.
