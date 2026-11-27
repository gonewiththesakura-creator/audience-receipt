# AGENTS.md — audience-receipt

Instructions for any coding agent working in this repo. The skill at
`skills/audience-receipt/SKILL.md` is the full contract; this file is
the short version.

## What this is

A local-first CLI that gives an indie founder an "audience receipt"
before building: audit who responders really are (buyer / peer /
passer-by / cannot-tell), a distribution-before-build checklist,
waitlist intent scoring, launch decay tracking, and honest-feedback
interview scoring. No cloud, no scraping, no logins, no uploads.
MIT.

## Build & test

```bash
npm install && npm run build   # tsc -> dist/
npm test                       # build + node --test test/ (synthetic fixtures only)
node dist/cli.js --help
```

Node >= 20. No runtime dependencies.

## Rules

- **Numbers only from the CLI.** Every classification, count,
  share and score comes from `node dist/cli.js` output or an
  `audience-receipt.json` it wrote. Never estimate, guess, or score
  by hand.
- **Only the user's own exports.** The tool reads CSV/JSON files the
  user exported themselves. Never scrape, log in, or fetch audience
  data from a platform. No export file, no audit — say so, don't
  invent responders.
- **Likes / follows / views score zero.** They are vanity, never
  buying intent. Never present a like count as demand.
- **The 70% peer-share rule is a heuristic, not a law.** Say so
  whenever it is cited. Under 30 labelled responders, no verdict —
  the sample is too small.
- **User labels beat the rules.** A label the user gave a responder
  always wins over the classifier.
- **The tool cannot create demand.** If no buyers exist, the correct
  output is "don't build". Don't soften that into encouragement.
- **Don't push.** Local commits only. Pushing to GitHub needs the
  user's explicit go-ahead in chat.
- **Don't change the license** (MIT) and don't add a paywall, license
  check, telemetry, or ads.
- **Tests use synthetic fixtures only.** Never paste real user data,
  real names, or real export files into tests, docs, or examples.
