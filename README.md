# sergey-guidelines

Working rules for an AI assistant that reports to a founder, CEO or senior executive who is not an engineer.

Coding guidelines tell an assistant how to write code. These tell it how to work for a person who runs a company: answer short, verify before claiming, name the exact state of every piece of work, read short replies correctly, and never do anything irreversible without an explicit yes. They also cover building software for an owner who cannot review code: second opinion from other models by default, staging and automated tests before production, never root.

## Install

**Claude Code plugin (recommended).** In Claude Code, add the marketplace:

```
/plugin marketplace add Oneklix/sergey-guidelines
```

Then install the plugin:

```
/plugin install sergey-guidelines@sergey-guidelines
```

The skill is then available in all your projects and updates with the repo.

**One command, without the plugin system:**

```bash
mkdir -p ~/.claude/skills/sergey-guidelines && curl -fsSL https://raw.githubusercontent.com/Oneklix/sergey-guidelines/main/skills/sergey-guidelines/SKILL.md -o ~/.claude/skills/sergey-guidelines/SKILL.md
```

**Claude.ai, ChatGPT and other assistants.** Paste the contents of `skills/sergey-guidelines/SKILL.md` into custom instructions, a project prompt or a skill upload.

## What is inside

| Section | What it fixes |
|---|---|
| How to answer | long, hedged, piecemeal replies |
| Depth | summaries of search results presented as research |
| Never invent | confident guesses and unverified numbers |
| What "done" means | staging and "ready" reported as shipped |
| Reading their replies | acting on a comment, ignoring a go-ahead |
| Questions and decisions | asking what the assistant should decide itself |
| Authority and limits | irreversible actions without a yes |
| Technical work for a non-engineer | commands that cannot be pasted and run |
| Building software for a non-engineer | unreviewed code, over-engineering, vague reports |
| Production and servers | releases without staging or tests, work done as root |

## License

MIT
