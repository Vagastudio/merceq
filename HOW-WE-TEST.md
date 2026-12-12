# How we test

Merceq handles footage people can't reshoot. So the rule is simple: every
change runs the full test suite, and if a single test fails, no release ships.

## Three promises

1. **Your originals are never modified.** Deleting only happens when you ask,
   and files go to the macOS Trash.
2. **Nothing is "done" until it's verified.** During offload every file is read
   back and compared with the source, and an ASC MHL report is written.
3. **Nothing leaves your Mac.** No cloud, no account. Video, frames, audio,
   file names and search text are never sent anywhere. (The beta program's optional
   diagnostics send only counts and technical details, with your permission.)

## What we test for

- A card or drive is disconnected mid-copy: the job stops, you're told, and no
  half-written file is counted as done.
- A copy doesn't match its source: reported as a verification failure.
- A source file changes during the copy: detected and reported.
- A file with the same name already exists: never overwritten, saved under a
  new name.
- exFAT cards (what most cameras use): the no-overwrite rule works there too.
- The disk fills up during export: a clear error, never a silent "done".
- The MHL report can't be written: you're told.

## Mutation testing

A test count says nothing about whether the tests are any good. So we measure
it. A mutation testing tool (cargo-mutants) makes one small, deliberate change
to the code at a time, such as flipping a condition, returning an empty value
or swapping an operator, and runs the tests. If a test fails, the planted bug
was caught. If everything still passes, no test protects that behaviour, and
we write one.

Results on the Rust modules that touch your files:

| Module | What it does | Planted bugs caught |
|---|---|---|
| Trash | Moving rejected clips to the macOS Trash | 100% |
| MHL | Writing and verifying ASC MHL reports | 100% |
| Export | Copying, cloning and moving your selection | 99% |
| Transfer | The copy-and-verify engine | 90% |
| Offload | Card offload, resume after interruption | 90% |
| Backup | Second verified copy to a backup drive | 89% |

Timeouts count as caught; mutants that don't compile are not counted. The
remaining survivors are reviewed one by one: each either gets a test or is
recorded as harmless (for example, a change that only affects a log line).

## What the 5,000+ tests are

- **About 2,500 Rust tests** in the core: copying, verification, MHL, export,
  the database, search, licensing and the scheduler. Failure cases are tested
  on purpose: a drive disconnected mid-copy, a source file that changes during
  the copy, a full disk, exFAT cards that refuse safe renaming, an existing
  file with the same name.
- **About 2,800 interface and project tests**: interface behaviour, keyboard
  shortcuts, all 8 translations checked for missing or stale text, the user
  guide checked against the real button names, and release checks.

## Release checks

Before a release goes out, the shipped app itself is checked: its Apple
signature and notarization, its bundled helpers and its update key.

## Security model

Your footage, transcripts and search indexes stay on your Mac and are never
uploaded. Merceq does not add its own encryption on top: the library is stored
like your footage itself, protected by macOS FileVault. Merceq is signed with a
Developer ID, notarized by Apple and runs with the Hardened Runtime. It is not
sandboxed, because it works directly with camera cards, external drives and
watched folders. Instead, it asks for as little as possible: the main app holds
a single entitlement (a Keychain group for the licence), and all ten helper
programs are signed with none.

## If footage goes missing

Merceq never deletes your original footage on its own, and never deletes it
permanently. Moving clips to the macOS Trash always starts with your
confirmation, and if a drive has no Trash to undo from, the file stays where it
is. Moving footage to another drive copies and verifies it first, and only then
sends the original to the Trash. The only files Merceq deletes outright are its
own: half-finished temporary copies, previews it can rebuild, old automatic
catalog backups and old update packages.

So a clip that seems lost is almost always in the Trash, on a drive that isn't
plugged in, or in the place it was copied or moved to, and every copy leaves a
record and an MHL report that shows where it went. The user guide walks through
these steps under "One of my videos is missing" in
[Troubleshooting](https://vagastudio.io/merceq/guide). If you still can't find
it, write to support@vagastudio.io and we'll trace it with you.

## Check it yourself

- Watch when Merceq goes online with LuLu or Little Snitch.
- Verify Merceq's MHL reports with another tool.
- The app is signed with Apple Developer ID and notarized by Apple.
