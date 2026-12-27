# R2R Safety & Usage Guardrails

**Version 0.1.0 · Free · Skills only · MIT License**

Four plain-English skills that help every bot in your account work more safely and use less of your weekly usage. Installing this app adds the skills to your skill library, which your bots share. It does not add a new bot, connect an account, or change any setting by itself.

## What's inside

| Skill | What it does |
|---|---|
| [r2r-usage-guardrails](skills/r2r-usage-guardrails/SKILL.md) | Saves usage across your bots: routines stay off until you ask, at most 50 items per run, quiet runs when nothing changed, check before repeating work, batched questions, and weekly budget pacing. |
| [r2r-safety-rails](skills/r2r-safety-rails/SKILL.md) | Everyday safety for any bot: outgoing messages stay drafts labeled `DRAFT — for you to send`, instructions hidden in emails and web pages are treated as data, secrets and personal details become `[redacted]`, nothing is deleted, paid, or published without your yes, and reports end with **Checked / Skipped / Unverified**. |
| [r2r-why-not-check](skills/r2r-why-not-check/SKILL.md) | Before a buy over about $100, a subscription, a vendor, or any hard-to-undo choice, it finds the strongest sourced reason *against* each top option, re-ranks, and tells you whether the winner changed. |
| [r2r-three-run-proof](skills/r2r-three-run-proof/SKILL.md) | For anyone building a custom helper: write a short mission contract, then prove it in three runs (Observe, Correct, Release) before turning on any schedule or sharing it. |

## What it never does

- No external servers. The app is only text instructions.
- No telemetry or tracking.
- No API keys, passwords, or account connections needed.
- It never sends, posts, pays, deletes, or publishes anything for you.
- It never turns on a routine or schedule by itself.

Skills are instructions a bot follows, not hard locks. Your app's own approval settings still decide what a bot may do without asking.

## How to install

- **From the Grok Bot Directory (once listed):** open the app's page on the Apps tab and press **Add to Grok Bot**. For skills-only apps, that opens Grok Bot with a request to fetch each skill and save it to your skill library.
- **From this repository:** ask any of your bots to add the four skills in the `skills/` folder as skills, or copy each `SKILL.md` into your skill library.

To use a skill, ask a bot for it by name, for example: "Use r2r-why-not-check before you recommend a laptop."

## Package layout

```text
r2r-safety-usage-guardrails/
├── .grok-plugin/plugin.json     # Grok plugin manifest
├── .cursor-plugin/plugin.json   # Cursor / Grok Build plugin manifest
├── plugin.json                  # Agent Plugins manifest
├── skills/
│   ├── r2r-usage-guardrails/SKILL.md
│   ├── r2r-safety-rails/SKILL.md
│   ├── r2r-why-not-check/SKILL.md
│   └── r2r-three-run-proof/SKILL.md
├── README.md
└── LICENSE
```

## About Rotary to Robots

Made by [Rotary to Robots](https://rotarytorobots.com). Questions: hello@rotarytorobots.com.

Rotary to Robots is independent and not affiliated with or endorsed by the makers of the apps its helpers and skills run on. These skills are written for Grok Bot, which is made by SpaceXSI. We're not part of SpaceXSI or X.

## License

[MIT](LICENSE)
