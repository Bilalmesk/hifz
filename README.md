# hifz

A sync planner whose exclusion rule is proved, not tested.

hifz (حفظ, preservation) reads a source tree and a destination tree, applies the exclusion rules in
force, and prints the plan: what would be copied, what skipped, what deleted, and what is left alone
because an exclusion protects it. **It writes nothing.** This first slice is the decision core plus a
read-only CLI around it.

The reason the project exists is one rule:

> **No file or directory that an exclusion protects is ever deleted, whatever the destination looks
> like.**

That is the class of bug that `--exclude-if-present` had in rclone (issue #4523, fixed by hand in
#10628): a directory excluded from the transfer could still be deleted at the destination, taking
the marker and everything beside it. Here the same rule is a model-checked property instead of a
review comment.

## The rule, precisely

A path is protected when either:

- `--exclude PATH` names it or one of its ancestors; or
- a directory at or above it holds a marker file named by `--exclude-if-present`, **in either tree**.

Protection is read from both snapshots on purpose. A marker that exists in the source but not yet at
the destination still protects the destination directory. If protection were read from the
destination alone, an engine could delete the marker first, or arrive before it, and then delete the
directory. That is exactly the wrong engine the checker is pointed at below.

The plan may emit `delete` only for a path that is unprotected **and** has no protected entry below
it, because deleting a directory deletes everything under it. A path the plan deletes gets one line;
its contents get none.

## What is proved

`blood test` runs a model check, not a bag of examples.

`proof.blood` states the world: four paths (`photos`, `photos/keep.txt`, `photos/.nobackup`,
`notes.txt`) and three exclusion rule sets (a marker only, a marker plus an excluded top-level file,
an excluded file nested inside an unprotected directory). The checker builds every well-formed source
and destination tree over those paths, freezes the plan the core returns for that tree pair, and then
applies the plan one line at a time in every order. Three invariants are checked in every reachable
state:

| invariant | what it says |
| --- | --- |
| `delete_planned_for_protected` | the plan proposes deleting a path an exclusion protects |
| `delete_planned_for_protected_dir` | the plan proposes deleting a directory that holds a protected entry |
| `protected_deleted` | a protected destination entry is gone after the plan has been applied |

The protection these invariants test against is written in the model, in bit masks over fixed
indices, and is not read from the core, which works in paths and strings. The check is not the core
agreeing with itself.

Result with Blood 0.0.28 on Linux x86-64:

```
proved: 39336 states, 119642 edges, depth 13
```

Every state reachable from the model's initial states was visited and every invariant held in all of
them. The walk is exhaustive, so the verdict is `Proved` and not `Bounded`.

### The checker is not vacuous

A proof from a checker that cannot fail is worth nothing. The same model carries a second engine that
reads protection from the destination tree only, which is the rclone bug shape, and the test asserts
the checker catches it. It reports:

```
caught: hifz-mutant photos custom:delete_planned_for_protected_dir after 3 steps
shortest path (3 steps): dst photos = 2; dst photos/keep.txt = 1; freeze
```

The destination holds `photos/` and `photos/keep.txt`; the source holds `photos/.nobackup`. The
destination-only engine does not see the marker, so it plans to delete `photos/keep.txt`, which the
exclusion protects. Three steps is the shortest way to that state, and the checker found it by
walking.

For the record: the first three runs of this proof found three bugs in my specification, not in the
core (protection counted paths that existed in neither tree; then it counted a source-only path as a
destination one; then it applied the marker rule to a rule set that carries no marker). Each came
back as a counterexample in two or three steps. That is the checker doing
its job on the specification before it ever agreed with the code.

## What is not proved

- **Not arbitrary trees.** The proof covers four paths, one marker name, two levels of nesting and
  three rule sets. A fifth path, a second marker name or a deeper tree is outside it.
- **The property tests are evidence, not proof.** `properties_tests.blood` runs 1,600 random worlds
  (eight seeds, 200 trials each) over trees of up to six paths with random kinds, sizes, times and
  rules, and checks the same rule with a second, independently written reading of what an exclusion
  protects. A guard test also asserts the trials actually contain protected destination entries
  (about 100 per 50 worlds), so the trials are not vacuous. Random trials cannot prove anything.
- **The executor is unproven, because there is none.** This slice never writes, renames or deletes
  anything, so nothing is proved about a run that fails halfway, about ordering guarantees at the
  destination, or about what happens when a delete is refused by the file system.
- **Type changes are not automated.** When one tree has a file where the other has a directory, the
  plan says `keep` and leaves the decision to a person.
- **Symlinks are not followed** and are not in the snapshot at all.
- **Modification times are compared exactly** (nanoseconds, from `stat`). There is no tolerance, no
  content hashing and no handling of a filesystem that stores times at a coarser resolution.
- Not covered at all: renames, permissions, ownership, extended attributes, hard links,
  case-insensitive or normalising filesystems, sparse files, resource forks.
- **Memory safety is a compiler claim, not a proof here.** Blood's ownership checker has known gaps,
  and the language catches some of what it misses with runtime traps (`use_after_free`,
  `double_free`, `bounds_check`, `integer_overflow`) instead of at compile time. This core uses no
  unsafe code, no FFI and no allocation beyond `Vec`, `Map` and `str`, so the surface is small, but
  "the compiler proved this program memory-safe" is not a claim this repository makes.

## Run it

Requirements: Blood 0.0.28, Clang 16 or newer, Linux x86-64 or macOS arm64 (Blood's Windows support
is experimental).

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Clang is needed to link a binary. Debian or Ubuntu 24.04 and newer: `sudo apt install clang lld`.
Ubuntu 22.04 ships Clang 14 and 15 only, so install a newer release from
<https://apt.llvm.org>, or set `BLOOD_CC` to a Clang 16+ binary. Without Clang, `blood run` and a
native `blood test` refuse; `blood test --engine vm` still runs.

The toolchain is pinned in `package.blood`:

```blood
toolchain: "0.0.28"
```

That is the version the proofs below were run with (`blood 0.0.28 (#de7e0ab5, store vintage
#b6a0044a)`). Blood is pre-alpha and moves weekly; the pin is what makes these numbers mean
something later.

```sh
blood check                     # typecheck and ownership
blood test                      # unit tests, the model check, the property tests
blood test 'hifz.proof_tests'   # the model check alone
blood build --release -o hifz
./hifz SOURCE DEST [--exclude PATH]... [--exclude-if-present NAME]...
```

`verify`, the model-checking library, is a test dependency fetched from the Blood repository at the
pinned tag (it is in `package.lock`). The first `blood test` on a fresh machine needs network for
that one package; the core and the CLI depend on nothing but `std`.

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

Exit codes: 0 plan printed, 1 a tree could not be read, 2 bad arguments.

## Layout

| file | what it holds |
| --- | --- |
| `plan.blood` | the decision core: pure, no I/O, no clock, no environment |
| `plan_tests.blood` | examples, including the rclone case and the nested-exclusion case |
| `proof.blood` | the model's world: paths, rule sets, tree encoding, the specification, the wrong engine |
| `proof_tests.blood` | the model check and the mutation check |
| `properties_tests.blood` | random tree pairs, a second reading of the rule, the vacuity guard |
| `main.blood` | the CLI: read two trees, print the plan, write nothing |

## Licence

MIT. See [LICENSE](LICENSE).
