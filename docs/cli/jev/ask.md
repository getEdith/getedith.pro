# `ed jev ask`

Asks one question in plain words, or sends a raw System One request with several
typed questions for scripts and agents.

```
ed jev ask --question <text> [--about <text>] [--option <text> ...] [--json]
ed jev ask [--request <file>|-] [--json]
```

Without `--option` the answer is how likely yes is. With two or more it is the
option Jev picks and how likely each one is. The answer is named `answer`.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--question <text>` | text | none | One question; `--request` is then ignored |
| `--about <text>` | text | empty | What Jev should know to answer it. Repeat it to pass a long text in parts |
| `--option <text>` | text, repeatable | none | An answer to choose from |
| `--request <file>` | path, or `-` for stdin | `-` | The request document |
| `--json` | flag | off | Emit JSON on stdout |

The document has a `state` (a string or a flat object of strings) and named
`questions`. `model` defaults to `jev-latest`.

```json
{
  "state": { "ticket": "I was charged twice" },
  "questions": {
    "team": {
      "type": "choice",
      "instructions": "Which team owns `ticket`?",
      "criteria": { "billing": "Payments and refunds", "tech": "Bugs and outages" }
    },
    "urgent": { "type": "noul", "instructions": "`ticket` needs a reply today." },
    "mood": { "type": "score", "instructions": "How upset is the customer?", "criteria": ["Calm", "Upset", "Angry"] }
  }
}
```

A choice takes 2 to 255 options and a score 2 to 10 levels. Identical requests
within ten minutes are answered from the agent's cache.

## `--json` shape

`answers` maps each question to `type` plus `noul`, `choice`, `probabilities`,
`score` and `confidence` as they apply, and `latencyMs` is the round trip.

- [`ed jev`](./README.md)
- [All command groups](../README.md)
