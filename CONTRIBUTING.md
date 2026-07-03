# Contributing

Thanks for looking. This is a small, opinionated lab - the one rule is that everything here has to **actually work** (tested, real, no demo magic). If your prompt or tool clears that bar, I'd love to see it.

## Ways to help

- **Found a bug or a case where a prompt misfires?** Open an [issue](../../issues) with what you ran, what you expected, and what happened.
- **Have a sharper version of an existing prompt?** Open a pull request with the change and a one-line "why it's better".
- **Want to add a new prompt?** Follow the format below and open a PR.

## Adding a prompt

One self-contained markdown file per prompt, under `prompts/`. Keep it paste-and-go for a stranger - no dependency on your personal setup. A good prompt file has:

1. **A one-line description** at the top - what it does, plain language.
2. **A short "how to use"** - 3-4 steps, including "turn web browsing on" if it needs the live web.
3. **A `CONFIG` block** (fenced) for the bits a user must personalise - city, interests, tone, formatting. This is the only part they should have to edit.
4. **The prompt itself**, clearly marked (e.g. between `=== PROMPT START ===` and `=== PROMPT END ===`).
5. **Optional power-user notes** at the bottom (e.g. how to run it agentically).

See [`prompts/whats-on.md`](prompts/whats-on.md) as the reference template.

## Style

- Short and direct. No filler, no marketing voice.
- Spaced hyphens ( - ), not em dashes.
- No made-up capabilities - if a prompt can't do something reliably, say so in the file.
- Test it before you submit it.

That's the whole process. Keep it useful.
