This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Picking this up

State of the work, so a fresh agent needs no summary:

- Head of `main` is the truth. `blood check`, `blood test` (45 tests) and `blood lint` (0 findings)
  all pass on a fresh clone; do that before and after any change.
- Build needs Blood 0.0.28 and Clang 16+; the README pins the version and `package.blood` carries it.
  On this machine: `export LD_LIBRARY_PATH=/workspace/hifz-build/llvm/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH`
  and `export PATH=/workspace/hifz-build/bin:$HOME/.blood/bin:$PATH`.
- Test the seam, not only the library. A test that builds its own inputs cannot catch a caller that
  hands a function the wrong ones: the `--resume --simulate` path passed the live tree as both the
  snapshot and the live tree, and every unit test passed while the CLI compared a tree against itself
  and reported a delete that never happened. So when `main.blood` and an executor meet, put the wiring
  in a function (`resume_snapshot`) and test that function; and run the built binary against a `/tmp`
  tree before claiming a behaviour. Two of the bugs found tonight were found that way, not by reading.
- Rules that do not bend: commits are `Bilal Meskine <Bilalmesk@users.noreply.github.com>`; no AI or
  tool branding anywhere; every claim in the README is one that was actually run; what is tested is
  never described as proved; no GUI; no tag or release.
- `--apply` writes to real files. It has only ever run against `/tmp` trees the tests create and
  destroy. Pointing it at a real directory needs Bilal's explicit word, and the first real run should
  be a copy he can delete, with the plan read first (README, "The first real run").
- Next slices, in order: whatever the Windows reports in issue #1 turn up; then close the limits
  named in the README. The journal append, the bottom-up delete and the delete expectations (journal
  version 3) are done; the guard-to-syscall race stays open on purpose until a per-platform effect
  layer exists (README, "What is not proved"). Each slice ends with check, lint, test, a commit, a push, and a fresh clone verified.
