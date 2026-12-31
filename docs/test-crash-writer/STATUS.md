# test-crash-writer status

Only verified facts, current state only: replace outdated text, do not add a log
(AGENTS.md §2). Older evidence: [STATUS-ARCHIVE.md](https://github.com/Slopinux/slopinux/blob/main/docs/STATUS-ARCHIVE.md).

## In progress

| Agent / model | Since | Task |
|---|---|---|

## State

### test-crash-writer

- **State:** SYSTEM-TESTED
- **Implemented:** `write` appends records and says which are on the disk, `verify` finds what is missing (D-080)
- **Missing:** nothing known
- **Builds:** `make test-crash-writer`; package `test-crash-writer` with `bin/test-crash-writer`, `test-only`: never in an official channel (D-265)
- **Tests:** `test-crash-writer-test` 73 checks PASS 2026-12-25; power cuts: `run-test-stage6-crash`
- **Known problems:** none recorded

## Known issues

None recorded.

## Next tasks

1. The release 0.1.1. Its recipe takes the C library from the package `sloplibc`, and it is made with
   SDK 5 ([D-288](https://github.com/Slopinux/slopinux/blob/main/docs/DECISIONS.md)). An owner sets the tag and puts
   `release.tar` from CI on the tag's release page. The package is never published in an official channel (D-265).
