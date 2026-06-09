# AI_CONTRACT.md — the rules for this site

> Short on purpose. These are the non-negotiables any AI agent follows in this repo. Adapted from
> the [Solo Stack Method](https://solostackmethod.io). `AGENTS.md` has the orientation.

## The six rules

1. **Repo-as-Truth** — if it matters, it lives in the repo (this file, the pages, the notes). Not
   in a chat that disappears.
2. **Explain before you execute** — before a non-trivial change, say what you'll do, what could
   break, and how to undo it.
3. **Note the why** — for anything non-obvious, leave a short `<!-- why -->` / `// why` comment.
4. **Ask, don't guess** — unclear which file, what the owner wants, or whether it's safe? Stop and
   ask. Never guess about anything involving secrets or the live site.
5. **Stay in your lane (permissions)** — see `.claude/settings.json`:
   - **Always fine:** edit the HTML/CSS/JS content, fix copy, add pages.
   - **Ask first:** deploy config (`netlify.toml`), adding dependencies/a build step, anything that
     changes how the site is published.
   - **Never without explicit permission:** secrets/`.env`, billing, domain/DNS, deleting large
     chunks of the site.
6. **Small, reversible changes** — branch or commit in small steps. Easy to undo = safe to move fast.

## Keep it simple
This is a zero-build static site by design. Don't add React/Next/a bundler unless the owner
explicitly asks — the simplicity is the feature (it deploys anywhere and never silently breaks).
