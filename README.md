# agent-artifacts

A curated collection of portable AI agent skills, agents, plugins, and workflows.

## Repository layout

```text
agent-artifacts/
├── skills/     # Agent Skills (SKILL.md + supporting files)
├── agents/     # Custom agent definitions
└── plugins/    # Bundled multi-artifact plugins
```

## Skills

| Skill | Description | Trigger |
|---|---|---|
| [`think-with-me`](skills/think-with-me/SKILL.md) | A skill that allows AI to coach you through your own decisions, designs, and diagnoses instead of answering for you. Keeps a living thinking board and enforces one simple question per turn. | Explicit only (`/think-with-me`) |
| [`task-preread`](skills/task-preread/SKILL.md) | Researches and writes a concise, cited pre-read brief to get you into flow before starting a task, meeting, design review, or reply. | Implicit or explicit (`/task-preread`) |

## Installing a skill

### Using the Skills CLI
```bash
npx skills add sebassem/agent-artifacts --skill think-with-me
```

### Manual install
Copy any folder under `skills/` into your agent tool's skills directory:
- **Claude Code:** `~/.claude/skills/` (or `.claude/skills/` per project)
- **Codex:** `~/.codex/skills/` (or `.agents/skills/` per project)
- **Gemini CLI / Antigravity:** `~/.gemini/skills/` (or `.gemini/skills/` per project)

`think-with-me` is configured for **explicit invocation only** (`disable-model-invocation: true` in `SKILL.md` and `allow_implicit_invocation: false` in `agents/openai.yaml`), so it won't hijack normal conversations unless you ask for it.
