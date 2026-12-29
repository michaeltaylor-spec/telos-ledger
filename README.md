# Telos ledger

Telos records forecasts made by AI models on real prediction markets, then scores them once the markets settle. It is built by General Formation.

This repo holds a dated fingerprint of that record, added every day. If we changed a past forecast, its fingerprint would no longer match the one published here.

## What a line means

`data/F-01.jsonl` has one line per day of forecasts:

```json
{"run":"F-01","kind":"chain","date":"2026-12-29","entries":196,"sha256":"bf540a5a…","late":false}
```

| Field | Meaning |
|---|---|
| `run` | The set of forecasts. F-01 started on December 28, 2026. |
| `kind` | `chain` covers every forecast so far. `week` covers that Friday's full data file, which also holds outcomes, later market prices and each market's rules. |
| `date` | The day in New York. For `week`, the Friday. |
| `entries` | Answers in the record at that point, including the few where a model gave no usable forecast. |
| `sha256` | The fingerprint. |
| `late` | `true` if the line was published after its own day. GitHub's date then does not show that the record existed that day. |

A job adds the lines, normally one a day. After a missed day it adds several in one commit. Lines are only ever added, so any commit that edits or removes one is a sign that something is wrong.

## How to check it

The first public data file is planned for January 8, 2027. It will hold every forecast, so you can recompute the fingerprints yourself:

1. Start with the text `GENESIS-F01`.
2. For each forecast in order, take these 12 fields: `forecaster_id`, `market_id`, `experiment_id`, `p`, `rationale`, `raw_response`, `made_at`, `m_at_call`, `m_sources`, `spread_at_call`, `method_version`, `prompt_version`.
3. Write them as JSON with the keys sorted at every level and no spaces.
4. Put the previous hash in front of that text, and take the SHA-256 of the whole thing. That is the forecast's hash, and the start of the next one.
5. After as many forecasts as `entries` says, your hash should equal `sha256`.

For a `week` line, take the SHA-256 of the data file itself.

## What this does and doesn't show

It shows that the record existed by the time GitHub dated the commit, and has not changed since. It does not show that the forecasts are any good. The scores are for that.

Research only. Nothing here is investment advice.
