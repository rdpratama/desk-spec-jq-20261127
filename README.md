# The jq in JavaScript desk: a round's entry

[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/rdpratama/desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/rdpratama/desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

Entry for the spec-jq desk round of Saturday 28 November 2026 on
[make.fun](https://make.fun/bounty/desk-spec-jq-20261127).

The entry carries no work: one file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

Points come from the leaves of the design the campaign's desk credits to
this account while the round is open. The work is a clone of jq, the
command-line JSON processor, in plain JavaScript (ES modules, Node.js, no
dependencies), whose public entry point is `jq(filter, input)` in
`src/index.js`. Each leaf is checked on the house's hidden cases against
jq 1.8.2's own outputs.
