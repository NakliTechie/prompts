<h1 align="center">prompts</h1>

<p align="center"><strong>Standalone prompts, one agent skill and one small Mac tool, each a file or folder you copy into what you already use.</strong></p>

<p align="center">Plain text. No install, no account, no server.</p>

## Use

Open a file, copy it, paste it into ChatGPT, Claude, Gemini or AI Studio as the system prompt or first message. The skill (`mailbox-triage/`) installs like any Claude Code skill: `cp -r mailbox-triage ~/.claude/skills/`. The Mac tool (`mac-display-idle-off/`) has its install steps in its own README.

| File | What it does |
|---|---|
| [`Editorial Caricature`](Editorial%20Caricature) | Image prompt: a pen-and-ink editorial caricature from a reference photo |
| [`acrylic_card`](acrylic_card) | Image prompt: a photorealistic transparent profile card held in a hand |
| [`music_critic`](music_critic) | Chat persona: a music critic and historian who adds context to your opinions |
| [`Zerodha Yield Calculator`](Zerodha%20Yield%20Calculator) | System prompt: Indian-market trade P&L, brokerage and tax calculator plus ledger |
| [`mailbox-triage/`](mailbox-triage) | Claude Code skill: triage mailboxes with read-only checks and a rules file that learns from corrections |
| [`mac-display-idle-off/`](mac-display-idle-off) | Mac script: turns the screen off when you walk away, even while agents' browser screenshots keep it awake |

## Moved out

The Claude Code session commands that used to live in `claude-code-commands/` are maintained elsewhere now:

- **[ntkit](https://github.com/NakliTechie/ntkit)** — 21 skills for the work around the code: decisions, audits, releases, handoffs.
- **[scholia](https://github.com/NakliTechie/scholia)** — the knowledge-vault pair, `/capture-nt` and `/ask-nt`, with the search engine they call.

## License

MIT. Pointers: [ntkit](https://github.com/NakliTechie/ntkit) · [scholia](https://github.com/NakliTechie/scholia) · [claude-code-commands/](claude-code-commands/README.md)
