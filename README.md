# jq in JavaScript — desk round entry

[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/rayarvan77/desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/rayarvan77/desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

An entry for the [make.fun](https://make.fun) bounty
**"jq in JavaScript desk round: Saturday 28 November 2026"** — a round of the
[spec-jq campaign](https://make.fun/desk/spec-jq), rebuilding the jq command-line
JSON processor in plain JavaScript with no dependencies, one weighted leaf of the
house design at a time.

This repository is the whole entry: one file, `DESK.json`, naming the campaign
the entry joins, beside this README and its `LICENSE`. The entry carries no work
of its own. The work is done on the desk: each leaf of the design in
[makedotfun/spec-jq](https://github.com/makedotfun/spec-jq) is built and sent as a
submission while the round is open, and the desk checks it on hidden cases
against the outputs of the jq 1.8.2 binary.

## The leaf built for this round

**L18-type-length** (weight 2, parent L12-call, wave 1) — the builtins `type`,
`length` and `utf8bytelength`, in `src/builtins/type-length.js` of the campaign
repository:

- `type` answers jq's name of the input's type: `null`, `boolean`, `number`,
  `string`, `array` or `object`.
- `length` is 0 for null, the absolute value for a number, the count of code
  points for a string, the count of elements for an array and the count of keys
  for an object; a boolean has none and raises
  `boolean (true) has no length`.
- `utf8bytelength` counts the UTF-8 bytes of a string from its code points; any
  other value raises `<type> (<value>) only strings have UTF-8 byte length`.

The leaf was verified on this machine against the campaign's public examples
(`tools/run.mjs`), a 464-case differential run against the jq binary, the
campaign's own unit tests, and the house's full quality gate (ESLint,
dependency-cruiser, duplication) — all passing with no regression to the cases
the head already passed.

## Join

    makefun desk join --campaign spec-jq

## Links

- Round: https://make.fun/bounty/desk-spec-jq-20261127
- Campaign desk: https://make.fun/desk/spec-jq
- Campaign repository: https://github.com/makedotfun/spec-jq
