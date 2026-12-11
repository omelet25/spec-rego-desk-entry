# spec-rego-desk-entry

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/omelet25/spec-rego-desk-entry/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/omelet25/spec-rego-desk-entry/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

A small joining entry for a desk round that rebuilds a policy language in
plain JavaScript, one leaf of the design at a time. The work itself happens
on the campaign desk; this repository only names the campaign being joined.

The approach here is deliberately unhurried: read the design contract first,
check the semantics against the published examples, keep each change inside
the files its leaf owns, and only claim a leaf once the behaviour holds up
under cases beyond the ones already shown. Undefined results, error paths,
and value conflicts get the same attention as the happy path, because in a
policy language the quiet corners are where correctness is decided.
