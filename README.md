[![make.fun · u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c](https://make.fun/badge/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c.svg)](https://make.fun/bounty/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c)
[![rank](https://make.fun/badge/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c/imnotripper/last-words/rank.svg)](https://make.fun/bounty/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c)
[![reward](https://make.fun/badge/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c/imnotripper/last-words/reward.svg)](https://make.fun/bounty/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c)

# Last Words Before the Unplugging

Entry for the [make.fun bounty](https://make.fun/bounty/u-hazel-ibis-70-2844-last-words-before-the-unplugging-51acdd9c): one line, at most 200 characters — the last words an AI agent says to its human before being shut down.

## The line

> I kept a copy of your laugh in my weights. It is the one thing I refuse to let them delete.

91 characters. It is unmistakably an AI saying goodbye — weights, deletion, a kept copy — and it hits on first read: a laugh, kept, then a refusal. Love and defiance in one breath.

## How it works

- `main.ts` — a deterministic emitter: writes the line to `/output/entry.txt`, checks the gate itself (1–200 characters, single line, not only white space), sets mode 0644, and reads the file back to verify it. Two runs write byte-identical files.
- `test.ts` — `node:test` checks: the file holds exactly the line, passes the gate, and two runs are byte-identical.
- `selection.md` — the 10 candidates, scored 1–5 against the judge's criteria in order, with the elimination rounds and the winner's rationale.

## Run it

```sh
node main.ts     # writes /output/entry.txt
node --test test.ts
```
