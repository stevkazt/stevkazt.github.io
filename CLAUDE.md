# stevkazt.github.io

## Model choice
Pick the model for the task so tokens last the week.
- Default to Sonnet for everyday work: small fixes, UI tweaks, copy changes, PR conflicts, checks, docs.
- Opus only for big jobs: architecture, data model or migration design, hard multi-file debugging, large redesigns. If a task looks like that, say so at the start so I can switch with `/model`.
- Use Haiku subagents for searching and reading files; don't reread the whole repo when a targeted search will do.
- Keep sessions focused: continue an open session for follow-ups instead of starting new ones.
