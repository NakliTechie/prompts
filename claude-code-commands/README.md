# Claude Code session commands — moved

These commands now live in **[NakliTechie/ntkit](https://github.com/NakliTechie/ntkit)**, as skills under `skills/<name>/`. That repo is the only maintained copy.

This folder used to hold a flat mirror (`commands/*.md`). The mirror was last synced on 2026-06-22 and had drifted from ntkit in all 18 files. It also could not carry the `references/` files that several skills now load. It was removed on 2026-09-24; the old files remain in this repo's git history.

Install from ntkit:

```bash
git clone https://github.com/NakliTechie/ntkit
cp -r ntkit/skills/* ~/.claude/skills/
```
