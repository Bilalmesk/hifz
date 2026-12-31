# hifz

A sync planner and executor whose exclusion rule is proved, not tested.

hifz (حفظ, preservation) reads a source tree and a destination tree, applies the exclusion rules in
force, prints the plan, writes that plan to a journal, and runs it over a snapshot of the destination
while recording every line it attempts — and can stop anywhere and resume from the record. By default
**it does not touch the trees**: the plan is a proposal and the executor applies it to an in-memory
copy. With `--apply` it does the work on the trees themselves, one line at a time, journalled before
each effect.

The reason the project exists is one rule:

> **No file or directory that an exclusion protects is ever deleted, whatever the destination looks
> like, in whatever order the actions run, and wherever the run stops.**

That is the class of bug that `--exclude-if-present` had in rclone (issue #4523, fixed by hand in
#10628): a directory excluded from the transfer could still be deleted at the destination, taking
the marker and everything beside it. Here it is a model-checked property, for the decision and for
the run, instead of a review comment.

## Where this stands

- **Built.** A decision core with no I/O; a snapshot executor that can be stopped and resumed; a
  journal on disk that names the trees and rules it was planned for, carries what each delete expects
  to find, and is appended rather than rewritten; a disk executor that copies and deletes for real,
  one line at a time, recorded before each effect.
- **Proved.** The rule above, for the decision (39,336 states) and for the run (22,795 states,
  depth 15), exhaustively, with five mutation gates that each assert the checker catches its own
  mutation.
- **Tested, not proved.** The disk path, and the journal's header check. Both are named as such in
  "What is not proved" rather than counted as proofs.
- **Not done.** Nothing has been run against a directory anyone cares about. No GUI, no release, no
  tag, no install script.
- **Next, in order.** Reports from the two people running the proof on Windows (issue #1); the first
  real run, which waits on Bilal and is described below; then the known limits in "What is not
  proved", of which the guard-to-syscall window and the whole-journal rewrite are the two that
  matter most.

## The rule, precisely

A path is protected when either:

- `--exclude PATH` names it or one of its ancestors; or
- a directory at or above it holds a marker file named by `--exclude-if-present`, **in either tree**.

Protection is read from both snapshots on purpose. A marker that exists in the source but not yet at
the destination still protects the destination directory. If protection were read from the
destination alone, an engine could delete the marker first, or arrive before it, and then delete the
directory.

The plan may emit `delete` only for a path that is unprotected **and** has no protected entry below
it, because deleting a directory deletes everything under it. A path the plan deletes gets one line;
its contents get none.

For a delete the plan records what it expects to find - how many entries under that path, and a
digest of their names - and both executors refuse the whole line when the live tree disagrees, so the
set of entries removed is always a subset of what the plan recorded. That holds for a resumed run too,
because the expectation is in the record rather than in memory. The snapshot executor compares the
live subtree against the destination snapshot it was handed; the disk executor compares it against the
record, which is the same set said the same way. A refusal reads, for example: `the destination
changed since the plan: 1 entry recorded for this line, 2 entries there now; nothing was deleted`, and
the same number of entries with different names is refused too.

The executor's guard is one rule: **a delete is refused when the live destination disagrees with the
plan**, meaning the path or anything under it is protected in the live tree at the moment of the
delete. The guard reads the live tree, not the plan's snapshot, because that is the only version
that survives something appearing between the plan and the action.

## What is proved

Two models, both walked exhaustively by `verify` (`blood test`), both with their invariants written
in bit masks over fixed indices and never read back from the code under test.

### 1. The decision core — 4 paths, 3 rule sets

`proof.blood` states the world: `photos`, `photos/keep.txt`, `photos/.nobackup`, `notes.txt` and
three rule sets (a marker only, a marker plus an excluded top-level file, an excluded file nested
inside an unprotected directory). The checker builds every well-formed source and destination tree
over those paths, freezes the plan the core returns, and applies it one line at a time in every
order.

| invariant | what it says |
| --- | --- |
| `delete_planned_for_protected` | the plan proposes deleting a path an exclusion protects |
| `delete_planned_for_protected_dir` | the plan proposes deleting a directory that holds a protected entry |
| `protected_deleted` | a protected destination entry is gone after the plan has been applied |

```
proved: 39336 states, 119642 edges, depth 13
```

### 2. The executor — 3 paths, 3 rule sets

`exec_model.blood` states the run: `photos`, `photos/keep.txt`, `photos/.nobackup` and three rule
sets. From every tree pair the checker freezes a plan and then runs the executor over it:

- it **records** a line and then **applies** it, in any order it likes;
- a file may **appear** in the destination after the plan was made (another process writing a
  marker, which is the case that separates a plan-time guard from a live one);
- it may **stop** at any point, and a stopped run takes no further action;
- it may **resume**, which returns it to exactly the state it was in before the stop.

| invariant | what it says |
| --- | --- |
| `protected_deleted` | a delete removed a path that was protected and present at the moment it was deleted |
| `deleted_beyond_plan` | the run removed something outside the subtrees the plan named |
| `applied_without_record` | a line was applied that the record does not name |

```
proved: 22795 states, 52180 edges, depth 15
```

Resume is in the model, and it adds edges but not states: resuming puts the world back in the state
it was in before the stop, which the walk had already visited. That is the argument for why a resume
cannot introduce a hazard the proof does not cover — the state it continues from is one the checker
has already explored from. What resume *can* break is the record, and the fifth gate is exactly
that.

Every state reachable from the initial states was visited and every invariant held in all of them.
Both walks are exhaustive, so both verdicts are `Proved` and not `Bounded`.

The executor model is smaller than the core model on purpose: it has to carry the journal, the
applied set and the killed set, and three paths keep the walk exhaustive in a few seconds. The core
model carries the wider world.

### The checker is not vacuous: five gates

A proof from a checker that cannot fail is worth nothing. Each gate is a test that asserts the
checker catches a specific wrong implementation, with the invariant it is supposed to break, and the
test fails if the mutation survives. If someone weakens a model, the gate goes red.

| gate | wrong implementation | what the checker reports |
| --- | --- | --- |
| core | protection read from the destination only (the rclone shape) | `delete_planned_for_protected_dir` after 3 steps: `dst photos = 2; dst photos/keep.txt = 1; freeze` |
| executor 1 | the delete guard computed once, at plan time | `protected_deleted` after 5 steps: `dst photos = 2; freeze; record photos; appear photos/.nobackup; apply photos` |
| executor 2 | `skip` and `keep` lines applied as deletes | `deleted_beyond_plan` after 5 steps: `src photos = 1; dst photos = 1; freeze; record photos; apply photos` |
| executor 3 | a line applied without recording it first | `applied_without_record` after 3 steps: `src photos = 1; freeze; apply photos` |
| executor 4 | a resume that rebuilds the journal and loses the outcomes | `applied_without_record` after 6 steps: `src photos = 1; freeze; record photos; apply photos; stop; resume` |

Gate `executor 1` is the one that matters most: it is the difference between a guard that reads the plan and a
guard that reads the world. The witness is exactly the hazard — a marker appears inside a directory
the plan had marked for deletion, and an executor that trusts its snapshot deletes the marker.

For the record: the first three runs of the core proof found three bugs in my specification, not in
the code. The first run of the executor proof found one more of the same kind (an invariant that
counted a path as lost when it had been deleted legitimately and only later re-appeared) plus two
wrong assertions in my own tests. Each real bug came back as a counterexample in a handful of steps.

## The executor

`exec.blood` is the run, and it is a pure function: source, the destination snapshot the plan was
made from, the live destination, the rules, the plan, and a limit on how many lines may be applied.

- **Plan, then apply.** The plan is computed from one snapshot; the executor is a separate pass.
- **Record before acting.** Every line attempted becomes a `Step` with `done`, `skip` or `refuse`
  and a note. A refused line says why. That record is what a stopped run leaves behind.
- **The guard reads the live tree.** A delete is refused when the path, or anything under it, is
  protected *now*.
- **A stop is a result, not an exception.** `--limit N` applies at most N lines; the run comes back
  with `stopped: true` and the record of what it did.
- **It says when it deletes more than the plan saw.** If a delete takes entries that were not in the
  snapshot the plan was made from, the note says how many.

The CLI hands the executor the same trees it planned from, and reads the destination once more
before applying, so the two differ only if something changed in between — which is the case the
guard exists for.

## The record, and resuming

`journal.blood` is the record on disk, and it is deliberately dumb text:

```
hifz-journal 3
src /home/me/photos
dst /mnt/backup/photos
rule ifpresent .nobackup
line 0 delete 2 007fd25b214f6d08 junk
line 1 skip notes
intent 0
out 0 done deleted 2 entries, one at a time
```

- **A delete line says what the plan expects to find.** `line 0 delete 2 007fd25b214f6d08 junk` is
  two entries under `junk` and a digest of their names. The executor compares that against what is
  there when the line runs and refuses the whole line when they differ, so an entry that appeared
  after the plan is never taken with the directory. The record carries it because a resumed run has
  no snapshot in memory: the journal is the only thing that knows what the plan saw.
- **The header names the trees and the rules.** A journal is a plan for one source, one destination
  and one set of rules, and it says which. `--resume` refuses a journal planned for other trees, or
  under other rules, with exit 2 and nothing touched. Before this, a journal was its own authority:
  `--resume old --apply srcA dstA` would take the actions of a plan made for `srcB`/`dstB` and
  delete them from `dstA`. A journal from version 1 does not say, so it cannot be resumed; plan
  again.
- **One line per action, one line per outcome**, in plan order. A path is the rest of its line, so a
  path with a space in it is fine; a path with a newline in it is refused at the point the journal is
  written, because it cannot be represented on one line.
- **Version 3.** A version 2 journal does not say what a delete expects to find, so it cannot
  authorise one: it is refused at parse with the reason and what to do about it - "this journal
  predates the expectation record, so it cannot be resumed; plan again". A version 1 journal says the
  same about the trees it was planned for.
- **A damaged journal is refused, not repaired.** A file whose last line is unfinished, whose header
  is wrong or missing, whose lines are out of order, or which names an action this program does not
  write comes back as one error line and exit 1. A half-written record is not a record.
- **The plan is written once, then the record is appended.** The plan goes to disk through a
  temporary file and a rename, so it is either the old one or the new one, never half of either; after
  that, each intent and each outcome is appended in place, one line at a time. A run of n lines
  therefore writes O(n) bytes rather than rewriting the whole journal twice per line, which is O(n²)
  and was the limit that mattered most for a large tree. What that costs: a crash in the middle of an
  append can leave a torn last line, and a journal that ends mid-line is refused, so recovering from
  that crash means planning again rather than resuming. That replan is safe because the plan comes
  from the two trees, never from the journal: the journal is what makes a resume cheap, and it is
  never the authority for what may be done. A torn tail costs the saving, not the work.

  Measured on this machine, one run of 300 lines under `strace`, counting every `write` and
  `pwrite64`: the whole-file rewrite wrote 5,330,533 bytes in 602 calls; appending writes 26,978
  bytes in the same 602 calls. The call count does not change, because there were always two records
  per line; what changes is that each call now carries one line instead of the entire journal.
- **Resume plans nothing.** The plan comes from the record; the trees are only read to re-check the
  guard and to see what is there now. A marker that appeared while the run was stopped still stops
  the delete on resume.

The property that matters is checked as a test over every stop point: for a plan of eight lines, a
run stopped after 0, 1, 2 … 8 lines and then resumed ends with exactly the tree an uninterrupted run
ends with, and with every line decided once. That is a test, not a proof — the proof for the run is
the model above.

## The disk executor

`disk.blood` is the same plan and the same guard, with real effects:

- **A delete is taken apart, not removed wholesale.** Every entry under the planned path is removed
  deepest first: files with `unlink`, directories with `rmdir`. Nothing is recursive, so a directory
  only disappears once it is empty, and an entry that appeared in the guard's window makes its
  directory's removal fail instead of going with it.
- **Record, then act, then record.** For every line: `intent <seq>` goes to the journal, then the
  effect, then the outcome. A run killed in between leaves an intent with no outcome, and a resume
  re-runs that line — safe because every effect is either idempotent (deleting what is already gone,
  creating a directory) or atomic (a copy goes to a temporary name and is renamed into place).
- **The guard reads the live tree, every line.** The destination is walked again before each effect,
  and a delete is refused when the path, or anything under it, is protected *now*.
- **Two refusals before it starts.** `--apply` without `--journal` is refused, so nothing happens
  that is not recorded first; and a source and destination that overlap (one inside the other, or
  the same path) is refused, so a tree cannot be synced into itself.
- **Stops and resumes on disk.** `--apply --limit N` stops after N effects; `--resume P --apply`
  picks up at the next undecided line, and a dangling intent is re-run.
- **A copy carries the source's modification time.** Set from the source after the rename, so a
  second plan over the same trees is empty and a sync that has already run does nothing. The first
  version did not do this, and every file was copied again on every run; the test that runs the plan
  twice and requires no copies the second time is there to catch it coming back.

Measured on scratch trees the tests create and destroy, not on anyone's files:

```
$ ./hifz /tmp/scratch/src /tmp/scratch/dst --exclude-if-present .nobackup --journal /tmp/scratch/j.txt --apply
run /tmp/scratch/src -> /tmp/scratch/dst (disk; every effect recorded before it happens)
rules: --exclude-if-present .nobackup
done   delete junk  (deleted)
skip   keep   photos  (no action)
skip   keep   photos/.nobackup  (no action)
skip   keep   photos/a.jpg  (no action)
skip   keep   photos/c.jpg  (no action)
recorded 5 of 5 lines: 1 done, 0 refused, 4 skipped; ran to the end
```

`junk/` is gone from the destination; `photos/` and everything in it is untouched, because the
marker protects it. Without `--apply` the same command prints the same plan and changes nothing.

## The first real run

Nothing here has touched a directory anyone cares about. Every measurement above is a scratch tree
the tests built and destroyed. When this is pointed at real files, the first run should be:

1. **A copy of one folder you can throw away**, not the folder itself and not its only copy.
2. **The plan first, with no `--apply`.** It prints what would be copied, deleted and kept, and
   changes nothing. Read it.
3. **`--apply` only after that**, on the copy, and the source left alone.
4. If anything looks wrong, delete the copy. Nothing has been lost, because nothing was written to
   the original.

The reason to be careful is not that the rule is unproved. It is that the disk path is tested, not
proved, and the tests were written by the same person as the executor.

## What is not proved

- **The disk, beyond what is tested.** The disk executor is tested on scratch trees, not proved. What
  is proved is the snapshot executor's protocol, which the disk executor follows line for line
  (record, then act); what is tested is the disk path, including a run stopped after one effect and
  resumed, a dangling intent, a marker appearing between plan and apply, and a copy onto the wrong
  kind. There is no `fsync` of file data and no durability proof for the rename.
- **The guard and the syscall are not one step.** The destination is checked, then the effect runs,
  so something can appear in that window. Deletes are narrowed as far as this design goes without it:
  nothing in the delete path is recursive, every entry is checked against the rule as it is removed
  rather than once for the subtree, and a directory is removed with `rmdir`, which only succeeds when
  it is empty. So a directory is removed only once nothing is left in it, and the recursive-delete
  class of loss is gone. An entry that appears after the plan is refused before anything is removed:
  the delete line carries what the plan expected to find, and a mismatch stops the whole line with the
  tree untouched. The race itself remains, and it is narrower than either of those: a protected file
  that appears between the check of that path and its own `unlink` is deleted, because those are still
  two steps.
- **Closing that race needs a per-platform effect layer, which is not built.** The check and the
  delete become one step with `unlinkat` relative to a nofollow directory fd. Blood does make that
  available to a program: it is not a toolchain limit, it is the package's `.Ffi` capability, which
  this package does not declare. It is not declared yet because `unlinkat` is POSIX: the tool is meant
  to run on Windows, where the equivalent is a different call, so closing the race here and leaving it
  open there would make the strongest claim platform-dependent. The fix is a per-platform effect layer
  designed on purpose, not a flag flipped in the delete path. Measured while deciding it: a throwaway
  package declaring `ffi: Ffi {}` compiled and ran a real check-then-`unlinkat` on a directory fd
  (`open_dir`, `DirFd.unlink_at`, `close_quiet`), so the next person does not have to repeat it.
- **The journal is appended, not rewritten, and that trade has a cost.** The plan is written once and
  every intent and outcome is added at the end, so a run of n lines writes O(n) bytes instead of the
  O(n²) the whole-file rewrite cost. What is lost is the rename per line: a crash during an append can
  leave a torn last line, which the reader refuses, so that crash is recovered by planning again, not
  by resuming. A copy is streamed, so file size is not the limit; the journal was.
- **Not arbitrary trees.** The core model covers four paths, the executor model three, one marker
  name, two levels of nesting and three rule sets each. A fifth path is outside both.
- **The executor model allows any order; the executor applies in plan order.** So the proof covers
  the implementation and then some, but it says nothing about an executor that reorders deletes
  across directories on purpose.
- **A kind change after the plan is not modelled.** If a path is a file at plan time and a directory
  at apply time, the executor refuses the copy; the model does not have that case.
- **The journal is not fsynced.** It is written through a temporary file and renamed, which protects
  the file from being half-written by this program, but nothing here says the rename survived a power
  cut. There is no durability proof.
- **The journal records actions and outcomes, not reasons.** A resumed line's note says it came from
  the record; the plan's own reason for that line is not carried.
- **The journal's trees are compared as written.** `/a/b` and `/a/./b` are the same directory and
  different strings, so a resume spelled differently from the plan is refused. That is strict, not
  wrong: it fails towards refusing rather than towards deleting.
- **The header check is tested, not modelled.** That a resume refuses another tree is a check on a
  file's header, not on the ordering of effects, so it lives in the tests rather than in the model.
  The modelled invariants are the four about effects: never delete what is protected, never act
  beyond the plan, never act without a record, never forget a record.
- **The snapshot is not in the journal.** A resumed run measures "appeared since the plan" from the
  resume point, not from the original plan.
- **The digest is not cryptographic.** It is FNV-1a over the sorted names, which catches a tree that
  changed between the plan and the run, and does not stop someone who edits the journal to match the
  tree. It is an integrity check on the plan's expectations, not a signature.
- **The property tests are evidence, not proof.** `properties_tests.blood` runs 1,600 random worlds
  over six-path trees with a second, independently written reading of the rule. A guard test asserts
  the trials actually contain protected destination entries, so they are not vacuous.
- Not covered at all: renames, permissions, ownership, extended attributes, hard links,
  case-insensitive or normalising filesystems, sparse files, resource forks. Symlinks are not
  followed. Modification times are compared exactly, in nanoseconds.
- **Memory safety is a compiler claim, not a proof here.** Blood's ownership checker has known gaps,
  and the language catches some of what it misses with runtime traps (`use_after_free`,
  `double_free`, `bounds_check`, `integer_overflow`) instead of at compile time. The core and the
  executor use no unsafe code, no FFI and no allocation beyond `Vec`, `Map` and `str`.

## Run it

Requirements: Blood 0.0.28, Clang 16 or newer, Linux x86-64 or macOS arm64 (Blood's Windows support
is experimental).

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Clang is needed to link a binary. Debian or Ubuntu 24.04 and newer: `sudo apt install clang lld`.
Ubuntu 22.04 ships Clang 14 and 15 only, so install a newer release from <https://apt.llvm.org>, or
set `BLOOD_CC` to a Clang 16+ binary. Without Clang, `blood run` and a native `blood test` refuse;
`blood test --engine vm` still runs.

The toolchain is pinned in `package.blood`:

```blood
toolchain: "0.0.28"
```

That is the version the proofs below were run with (`blood 0.0.28 (#de7e0ab5, store vintage
#b6a0044a)`). Blood is pre-alpha and moves weekly; the pin is what makes these numbers mean
something later.

```sh
blood check                     # typecheck and ownership
blood test                      # 45 tests: unit, two model checks, five gates, property tests, disk
blood test 'hifz.proof_tests'   # the core model alone
blood test 'hifz.exec_tests'    # the executor model, the gates and the executor tests
blood test 'hifz.journal_tests' # the journal, the refusals, and resume over every stop point
blood test 'hifz.disk_tests'    # the disk executor on scratch trees, including a stopped run
blood build --release -o hifz
./hifz SOURCE DEST [--exclude PATH]... [--exclude-if-present NAME]... \
       [--simulate [--limit N]] [--journal PATH] [--resume PATH] [--apply]
```

`verify`, the model-checking library, is a test dependency fetched from the Blood repository at the
pinned tag (it is in `package.lock`). The first `blood test` on a fresh machine needs network for
that one package; the core, the executor and the CLI depend on nothing but `std`.

### What the CLI prints

```
$ ./hifz /tmp/demo/src /tmp/demo/dst --exclude-if-present .nobackup
plan /tmp/demo/src -> /tmp/demo/dst (nothing will be written)
rules: --exclude-if-present .nobackup
delete junk  (only at the destination)
skip   notes  (directory on both sides)
copy   notes/todo.md  (only in the source)
keep   photos  (excluded: inside photos, which holds .nobackup)
keep   photos/.nobackup  (excluded: inside photos, which holds .nobackup)
keep   photos/a.jpg  (excluded: inside photos, which holds .nobackup)
keep   photos/b.jpg  (excluded: inside photos, which holds .nobackup)
keep   photos/c.jpg  (excluded: inside photos, which holds .nobackup)
copy 1, skip 1, delete 1, keep 5
```

`photos/c.jpg` exists only at the destination and would normally be deleted. The marker protects the
directory, so it is kept. Drop the `--exclude-if-present` flag and the same trees produce
`delete photos/.nobackup`, `delete photos/c.jpg`.

The same trees with `--simulate --limit 2` — the executor, cut short:

```
$ ./hifz /tmp/demo/src /tmp/demo/dst --exclude-if-present .nobackup --simulate --limit 2
run /tmp/demo/src -> /tmp/demo/dst (snapshot; the disk is not touched)
rules: --exclude-if-present .nobackup
done   delete junk  (deleted)
skip   skip   notes  (directory on both sides)
recorded 2 of 8 lines: 1 done, 0 refused, 1 skipped; stopped early
```

With `--journal P`, the same run writes the plan to `P` first, so a run that dies before it starts
still leaves what it was going to do:

```
$ ./hifz /tmp/demo/src /tmp/demo/dst --exclude-if-present .nobackup --journal /tmp/demo/journal.txt
...
journal: /tmp/demo/journal.txt (8 lines)
```

And `--resume P` continues from that record, appending outcomes as it goes:

```
$ ./hifz /tmp/demo/src /tmp/demo/dst --exclude-if-present .nobackup --resume /tmp/demo/journal.txt --limit 2
run /tmp/demo/src -> /tmp/demo/dst (resumed from /tmp/demo/journal.txt; the trees are not touched)
rules: --exclude-if-present .nobackup
done   delete junk  (deleted)
skip   skip   notes  (from the journal)
recorded 2 of 8 lines: 1 done, 0 refused, 1 skipped; stopped early
```

Running the same command again picks up at line 2 and finishes. A journal that ends mid-line is
refused with `hifz: the journal ends mid-line` and exit 1.

Exit codes: 0 plan printed, 1 a tree or journal could not be read or written, 2 bad arguments.

## Layout

| file | what it holds |
| --- | --- |
| `plan.blood` | the decision core: pure, no I/O, no clock, no environment |
| `exec.blood` | the executor: apply a plan to a snapshot, record every line, refuse when the live tree disagrees, resume from a record |
| `journal.blood` | the record on disk: write the plan, append intents and outcomes, read it back, refuse a damaged one |
| `disk.blood` | the disk executor: real copies and deletes, record before each effect, guard on the live tree |
| `proof.blood` | the core model's world: paths, rule sets, tree encoding, the specification, the wrong engine |
| `exec_model.blood` | the executor model's world: recording, applying, appearing, stopping |
| `proof_tests.blood` | the core model check and its gate |
| `exec_tests.blood` | the executor model check, its four gates, and the executor's own tests |
| `journal_tests.blood` | the journal round-trip, its refusals, and resume over every stop point |
| `disk_tests.blood` | the disk executor on scratch trees: copy, refusal, stop and resume, dangling intent |
| `plan_tests.blood` | examples, including the rclone case and the nested-exclusion case |
| `properties_tests.blood` | random tree pairs, a second reading of the rule, the vacuity guard |
| `main.blood` | the CLI: read two trees, print the plan or the run, write nothing |

## Licence

MIT. See [LICENSE](LICENSE).
