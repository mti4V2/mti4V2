# Hi, I'm mti4V2 👋

I do independent security research, mostly on code that has to survive untrusted input. A lot of it starts with a tiny file that shouldn't crash something: a PDF, a log line, a contract call, a public endpoint. I'd rather show a small repro than make a big claim.

## What I spend time on

- Open-source parsers and small developer tools: malformed input, fuzzing, DoS fixes.
- EVM contracts: reading the code first, then checking suspected issues on a local fork.
- Public web/API surfaces: only what's reachable without an account.

## Selected patches

Only fixes that have been merged upstream are listed here.

- `parse`: bounded the `{:ts}` day field to avoid an `OverflowError` (merged) - https://github.com/r1chardj0n3s/parse/pull/319

## How I report

Private first. Nothing goes public until there's a fix or an agreed embargo, usually around 90 days.

## Reach me

GitHub issues or DM.