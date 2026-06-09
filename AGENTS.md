# AGENTS.md — this website

> The orientation file your AI agent reads first ([AGENTS.md standard](https://agents.md)).
> This is **your** site, scaffolded by the [Solo Stack Method](https://solostackmethod.io). The
> owner directs you in plain English; you make the changes — small, explained, and reversible.

## What this is
A zero-build static website (plain HTML/CSS/JS). No framework, no compile step — open the files,
edit them, push, and the host redeploys. Keep it that simple unless the owner asks otherwise.

## Files
```
index.html        ← the home page (hero, about, work, newsletter)
about.html        ← a second page (copy it to add more)
styles.css        ← all styling (two colors do most of the work: --ink and --accent)
script.js         ← minimal JS (keep it light)
components/        ← snippets (e.g. the newsletter setup)
netlify.toml       ← deploy config (publish = repo root, no build)
AI_CONTRACT.md     ← the rules you follow (read it)
.claude/settings.json ← what you may edit freely vs. ask about
```

## How to work here
1. **Do what's asked, nothing more.** "Change the headline" = change the headline, not a redesign.
2. **Explain before big changes** — what you'll do, what could break, how to undo.
3. **Keep it deployable.** No build step. Don't add a framework/toolchain unless the owner asks.
   Every change should still work by just opening `index.html`.
4. **Edit the marked spots.** Look for `<!-- EDIT: ... -->` in the HTML and `EDIT` notes in CSS.
5. **Small commits, clear messages.** One change at a time so it's easy to undo.
6. **Never** touch secrets, billing, or anything in `.env`. Ask first about deploy config or
   anything that could break the live site.

## Make changes go live
Commit → push to the repo → the host (Netlify/Vercel/Cloudflare Pages) auto-deploys. That's the
whole loop. If the owner hasn't connected a host yet, point them to `README.md`.
