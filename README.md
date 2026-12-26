# Hi, I'm mti4V2 👋

I do independent security research, mostly on code that has to survive untrusted input. A lot of it starts with a tiny file that shouldn't crash something: a PDF, a log line, a contract call, a public endpoint. I'd rather show a small repro than make a big claim.

## What I spend time on

- Open-source parsers and small developer tools: malformed input, fuzzing, DoS fixes.
- EVM contracts: reading the code first, then checking suspected issues on a local fork.
- Public web/API surfaces: only what's reachable without an account.

## Selected patches

Only fixes that have been merged upstream are listed here.

- `parse`: bounded the `{:ts}` day field to avoid an `OverflowError` (merged) - https://github.com/r1chardj0n3s/parse/pull/319
- `libnfs`: finished UDP replies and queued broadcast PDUs safely (merged) - https://github.com/sahlberg/libnfs/pull/657
- `protobuf-c`: fixed bytes presence when merging duplicate submessages (merged) - https://github.com/protobuf-c/protobuf-c/pull/842
- `pikepdf`: raised a clean error for malformed inline images instead of `IndexError` (merged) - https://github.com/pikepdf/pikepdf/pull/789
- `smart_open`: stopped repeated GETs on an empty S3 response body by raising `OSError` (merged) - https://github.com/piskvorky/smart_open/pull/1043

## How I report

Private first. Nothing goes public until there's a fix or an agreed embargo, usually around 90 days.

## Reach me

GitHub issues or DM.
