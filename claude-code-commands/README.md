# Claude Code session commands — moved

The commands that used to live here are skills in two repos now:

- **[NakliTechie/ntkit](https://github.com/NakliTechie/ntkit)** — 21 skills for the work around the code (`/scaffold-nt`, `/resume-nt`, `/forward-pass-nt`, `/windup-nt`, …).
- **[NakliTechie/scholia](https://github.com/NakliTechie/scholia)** — the knowledge-vault pair, `/capture-nt` and `/ask-nt`, with the `scholia` search engine they call.

This folder used to hold a flat mirror (`commands/*.md`). The mirror was last synced on 2026-06-22 and had drifted in all 18 files, and its flat format could not carry the `references/` files several skills load. It was removed on 2026-09-24; the old files remain in this repo's git history.

```bash
git clone https://github.com/NakliTechie/ntkit && cp -r ntkit/skills/* ~/.claude/skills/
git clone https://github.com/NakliTechie/scholia && cp -r scholia/skills/* ~/.claude/skills/
```
