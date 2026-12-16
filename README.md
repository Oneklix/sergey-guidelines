# sergey-guidelines

Working rules for an AI assistant that reports to a founder, CEO or senior executive who is not an engineer.

Coding guidelines tell an assistant how to write code. These tell it how to work for a person who runs a company: answer short, verify before claiming, name the exact state of every piece of work, read short replies correctly, and never do anything irreversible without an explicit yes. They also cover building software for an owner who cannot review code: second opinion from other models by default, staging and automated tests before production, never root.

## Install

### Fastest: ask your AI to do it

Copy this into Claude, ChatGPT or any other assistant:

```
Set up the "sergey-guidelines" skill for me: https://github.com/Oneklix/sergey-guidelines
Read the README there and use the install method that fits you.
If you can install skills or plugins yourself, install it.
If you cannot, read https://raw.githubusercontent.com/Oneklix/sergey-guidelines/main/skills/sergey-guidelines/SKILL.md, follow those rules for the rest of this conversation, and tell me in three steps how to make them permanent in your settings.
```

A coding agent (Claude Code, Codex and similar) installs it. A chat assistant with web access reads the rules, applies them in that chat and tells you where to paste them so they stay. If your assistant cannot open links, use one of the manual ways below.

### Claude (claude.ai or the desktop app) - no terminal

1. Download [`dist/sergey-guidelines.zip`](https://github.com/Oneklix/sergey-guidelines/raw/main/dist/sergey-guidelines.zip).
2. In Claude open **Settings → Capabilities → Skills** and upload the zip.
3. Turn the skill on. Claude will use it when you work on company tasks.

After the skill is updated here, download the zip again and upload it in place of the old one.

### ChatGPT - no terminal

1. Open [`chatgpt/instructions.md`](chatgpt/instructions.md) and copy all of it.
2. Paste it into the **Instructions** of a Project or of your own GPT.

For the small **Custom instructions** box in Settings → Personalization, use the one-paragraph [`chatgpt/instructions-short.md`](chatgpt/instructions-short.md) instead.

### Any other assistant

Paste `chatgpt/instructions.md` into its system prompt or custom instructions.

### Claude Code - for developers

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add Oneklix/sergey-guidelines
/plugin install sergey-guidelines@sergey-guidelines
```

Or with one command, without the plugin system:

```bash
mkdir -p ~/.claude/skills/sergey-guidelines && curl -fsSL https://raw.githubusercontent.com/Oneklix/sergey-guidelines/main/skills/sergey-guidelines/SKILL.md -o ~/.claude/skills/sergey-guidelines/SKILL.md
```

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
