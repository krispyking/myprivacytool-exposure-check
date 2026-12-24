# Exposure Check — a Claude skill by MyPrivacyTOOL

A guided internet exposure check for Claude. It helps a person understand what
data brokers, public records, social accounts, forgotten accounts, data
breaches and browser signals may show about them — what each means, what to do
first, and when to stop and get the right help.

This is a **skill-only** plugin. There is no connector, no API call, no account
and no data collection.

## What's inside

```
exposure-check/
├── .claude-plugin/plugin.json
├── skills/exposure-check/SKILL.md
├── README.md
└── LICENSE
```

- `skills/exposure-check/SKILL.md` — the skill itself: the six exposure
  categories, the order of work, the stop-and-hand-over rules and the one next
  step to the free MyPrivacyTOOL scan.
- `.claude-plugin/plugin.json` — the Claude plugin manifest.

## Install

**Claude Code (one session, no install):**

```bash
claude --plugin-dir /path/to/exposure-check
```

**claude.ai / Cowork:** zip the `exposure-check` folder and upload it on the
plugins page. Or add a marketplace that lists it.

## Use

Ask Claude, for example:

- "What does the internet know about me?"
- "Am I exposed?"
- "Check my digital footprint."
- "How do I remove my personal information?"

The skill is triggered when the user's question matches its description. It
can be useful without any connector: it is a structured method, not a lookup.

## What the skill does — and does not do

Does: asks two consent questions, maps six exposure categories, explains what
to do first, tells the user when to stop and contact a bank, platform, police
or a professional, and ends with **one** link to the free scan.

Does not: scan, call an API, look anything up, or store anything. It does not
ask for passwords, codes or identity numbers, and it does not look up another
person without consent. It is general information, not legal advice.

## Validate

```bash
claude plugin validate ./exposure-check --profile directory --strict
```

Requires Claude Code 2.1.305 or later.

## Links

- Website · [myprivacytool.io](https://www.myprivacytool.io/)
- [Free exposure scan](https://www.myprivacytool.io/am-i-exposed)
- [Privacy policy](https://www.myprivacytool.io/privacy)
- [Terms](https://www.myprivacytool.io/terms)
- [Contact / support](https://www.myprivacytool.io/contact)
- Source: [plugins/ai-plugins/exposure-check](https://github.com/krispyking/myprivacytool-exposure-check)

## License

MIT © 2026 MyPrivacyTOOL. See `LICENSE`.
