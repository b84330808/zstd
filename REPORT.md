# zstd hardening / bug-fix report

- Upstream: https://github.com/facebook/zstd, PR base branch `dev` (CONTRIBUTING.md: "create your branch from `dev`"; `git remote show upstream` reports HEAD branch `dev`)
- Upstream `dev` at the time of this work: `49cf51799ea051457f57243527aa2058f999f005`
- Fork: https://github.com/b84330808/zstd
- Every fix branch below is one commit on top of that `dev`, authored `b84330808 <b84330808@gmail.com>`, with no AI trailer in the commit message.
- Nothing was posted, pushed or opened upstream.

| # | Fix branch (on the fork) | Commit | Area |
|---|---|---|---|
| 1 | `fix-patch-from-empty-input` | `ad954f0a64e47e2439a3352fc35b8c3d1553a1ab` | `programs/fileio.c` (CLI) |
| 2 | `pzstd-reject-overflowing-numbers` | `7b702bd2a72e63ef79010903263944198c8dc5a1` | `contrib/pzstd` |
| 3 | `skippable-frame-dictid-zero` | `17b198b0e7fe05391679447b9275a06a2fd0c450` | `lib/decompress` (public API) |

None of these is a security issue. They are an assert abort on valid input, unchecked integer wrap-around in option parsing, and a wrong API return value. No private finding came up in this session.

---

## Policy notes (upstream `dev`)

- **CONTRIBUTING.md, Pull Requests:**
  1. Branch from `dev`.
  2. Add tests.
  3. Ensure the test suite passes.
  4. Complete the CLA.
  5. Search open PRs and issues first.
  6. One fix or one topic per PR.
  7. A bug fix must come with a reproducer, or a test that fails without the fix.
  8. **"If AI or other automated tools were used to find the problem or write the change, say so in the pull request description."**
  9. Security bugs must not go in a public PR (SECURITY.md: Meta Bug Bounty, https://www.facebook.com/whitehat).
- **AI policy:** AI-assisted PRs are allowed but **disclosure is required**. The PR template has a checklist item "I stated below whether AI or other automated tools were used" and a **Tools used** section. Every PR body draft below includes that section. I found no outright ban and no `AGENTS.md`/`CLAUDE.md` in the repo.
- **Review bar:** `lib/` and `programs/` get full review. `contrib/` has "more freedom in scope and style" but must be correct. `lib/legacy/` is frozen (only memory-safety and regression fixes). None of the fixes touch `lib/legacy/`.
- **CLA:** Meta CLA required (https://code.facebook.com/cla). The user signs it at PR time. **No DCO / Signed-off-by is required**, so commits are not `-s`.
- **PR template** (`.github/PULL_REQUEST_TEMPLATE.md`) sections: **What and why**, **Checklist** (searched PRs/issues; bug fix has reproducer or failing test; perf numbers; AI/tools statement), **Tools used**. The drafts below follow it.
- **Text aimed at AI agents:** none found in the repo, the issue templates or the PR template, apart from the AI-disclosure rule above, which is ordinary contributor policy.

## How competing PRs were searched (applies to all three fixes)

The GitHub search/REST API and github.com web pages for `facebook/zstd` were not reachable from this session: search returned 422, REST said the repo is not attached, the web returned 403. So the search was done from git:

1. `git fetch upstream '+refs/pull/*/head:refs/remotes/upstream-pr/*'` fetched the head of **every** upstream PR (3237 refs, PR #1 to #4889), whatever its state: open, closed or merged.
2. After unshallowing, each PR head was classified. A PR whose head is an ancestor of `upstream/dev` is merged, and its change is already in `dev`, where all three bugs still reproduce. Every other PR (open, or closed without merge: 955 of them) had its diff against `merge-base(dev, PR)` saved.
3. Those diffs were grepped for the functions, identifiers and files each fix touches (details per fix below).

Limitation: git refs don't carry the open/closed state or titles, so "unmerged" means open **or** closed-unmerged; the head commit subject is shown instead of the PR title. Three refs (#2383, #4797, #4798) share no history with `dev`. Their subjects are unrelated: CDict API docs, a zlib-style file API, and COVER_selectDict. **Issues could not be searched at all**, so there may be an open issue for these bugs. Re-check on GitHub before opening each PR:

- https://github.com/facebook/zstd/pulls?q=is%3Apr+patch-from+empty
- https://github.com/facebook/zstd/pulls?q=is%3Apr+pzstd+overflow
- https://github.com/facebook/zstd/pulls?q=is%3Apr+getDictID_fromFrame
- the same queries under `/issues`

PRs #4603 ("Update README.md", deletes 580 files) and #4740 (a "native Zig implementation" that deletes most of the tree) show up in many greps only because they delete the files. They are not fixes.

---

## Fix 1: `zstd --patch-from=REF <empty file>` aborts on an assertion

- **Branch:** `fix-patch-from-empty-input`
- **Commit:** `ad954f0a64e47e2439a3352fc35b8c3d1553a1ab`
- **Files:** `programs/fileio.c` (1 line + comment), new `tests/cli-tests/compression/patch-from.sh`

**Bug.** `FIO_adjustParamsForPatchFromMode()` computes `FIO_highbit64(maxSrcFileSize) + 1`, and `FIO_highbit64()` does `assert(v != 0)`. When the file to compress is empty, `maxSrcFileSize == 0`. `programs/fileio.c` uses `<assert.h>` and the CLI is built without `NDEBUG` by default, so the **plain `make` build of `zstd` aborts (SIGABRT, exit 134)**:

```
$ head -c 1000 /dev/urandom > dict; : > empty
$ ./zstd -f --patch-from=dict empty -o empty.zst
zstd: fileio.c:1233: FIO_highbit64: Assertion `v != 0' failed.
Caught SIGABRT signal, printing stack:
...
```

**Fix.** Use `ZSTD_WINDOWLOG_MIN` as the source window log when the source is empty. That is the value the existing clamp `MAX(ZSTD_WINDOWLOG_MIN, MIN(ZSTD_WINDOWLOG_MAX, fileWindowLog))` already picked for any tiny source, and what an `NDEBUG` build effectively did (`highbit64(0)` returned 0, so the log was 1 and was clamped up to 10). The other caller, `FIO_highbit64(windowSize)` in `FIO_zstdErrorHelp()`, only runs on `frameParameter_windowTooLarge`, where `windowSize > memLimit > 0`, so it needs no change. No other `highbit` helper in `programs/` has this problem.

**Test.** New cli-test `compression/patch-from.sh`: it compresses an empty file with `--patch-from`, decompresses it, and compares the result. It sits in `cli-tests` rather than `playTests.sh` because the existing patch-from tests in `playTests.sh` only run with `--test-large-data`.

**Commands and output**

```
make -C tests zstd datagen
cd tests/cli-tests && ./run.py compression/patch-from.sh
```

Fail-before (fix reverted, test kept):
```
FAIL: compression/patch-from.sh
FAIL: compression/patch-from.sh.check_exit
Exit code mismatch! Expected 0 but got 134
----------------------------------------
FAIL: compression/patch-from.sh
FAILED 1 / 1 tests!
```

Pass-after:
```
PASS: compression/patch-from.sh
PASS: compression/patch-from.sh.check_exit
PASS: compression/patch-from.sh.check_stderr
PASS: compression/patch-from.sh.check_stdout
----------------------------------------
PASSED all 1 tests!
```

Wider runs with the fix:
- `make -C tests test-cli-tests`: 44/45 passed. The one failure, `file-stat/compress-file-to-dir-without-write-perm.sh`, **also fails on unmodified `dev`**, because the container runs as root and the write-permission check doesn't apply.
- `make -C tests test-zstd ZSTDRTTEST=` (playTests.sh, short mode): exit 0.

**Competing PRs (all states):** grepped the unmerged PR diffs for changed lines with `FIO_highbit64` or `fileWindowLog`, and for hunks in `FIO_adjustParamsForPatchFromMode`. The only hits were #1940, #1959 and #2637, which are the old PRs that added this code; they are squash-merged and already in `dev` (for example `d4548c96c fileio: clamp value of windowLog in patch-mode (#2637)`). The other hits were the mass-deletion PRs #4603 and #4740. **No competing fix.**

**PR title:** `fileio: don't abort on --patch-from with an empty source file`

**PR body draft:**

```
**What and why**

`zstd --patch-from=REF empty` aborts:

    zstd: fileio.c:1233: FIO_highbit64: Assertion `v != 0' failed.

FIO_adjustParamsForPatchFromMode() computes the source window log with
FIO_highbit64(maxSrcFileSize), which requires v > 0. For an empty file
maxSrcFileSize is 0. The CLI keeps assert() enabled in its default build, so
this crashes the regular `zstd` binary.

An empty source only needs the smallest window, so this uses ZSTD_WINDOWLOG_MIN
in that case. That is the window log the clamp just below already selects for
any small source, so nothing changes for non-empty sources. The other
FIO_highbit64() caller (FIO_zstdErrorHelp) only runs when windowSize > memLimit,
so it can't see 0.

Adds a cli-test that round-trips an empty file with --patch-from. Without the
fix it fails with exit code 134 (SIGABRT).

**Checklist**

- [x] I searched open pull requests and issues: this problem is not already being addressed.
- [x] Bug fix: it comes with a reproducer or a test that fails without the fix.
- [ ] Performance change: n/a
- [x] I stated below whether AI or other automated tools were used.

**Tools used**

An AI coding assistant (Claude Code) found the problem, wrote the change and the
test. I reviewed the change and the test results.
```

---

## Fix 2: pzstd numeric options silently wrap around on overflow

- **Branch:** `pzstd-reject-overflowing-numbers`
- **Commit:** `7b702bd2a72e63ef79010903263944198c8dc5a1`
- **Files:** `contrib/pzstd/Options.cpp`, `contrib/pzstd/test/OptionsTest.cpp`

**Bug.** `parseUnsigned()` in `contrib/pzstd/Options.cpp` accumulates digits into an `unsigned` with no overflow check. It is used for the compression level (`-#`) and the thread count (`-p #`), so out-of-range values wrap around modulo 2^32 and are then accepted:

```
$ pzstd -4294967299 -p 1 -f src -o src.pz        # 2^32+3 -> compresses at level 3, exit 0
$ pzstd -p 4294967297 -3 -f src -o src.pz2       # 2^32+1 -> runs with 1 thread, exit 0
$ pzstd -p 4294967296 -3 -f src -o src.pz2       # 2^32   -> 0 threads:
Invalid arguments: # of threads not specified and unable to determine hardware concurrency.
```

The zstd CLI rejects such values with `readU32FromCharChecked()`.

**Fix.** `parseUnsigned(const char** arg, unsigned& result)` now returns `false` when the next digit would overflow, using a `(UINT_MAX - digit) / 10` guard. Both call sites then fail option parsing with a message naming the value:

```
$ pzstd -4294967299 -p 1 -f src -o src.pz
Invalid compression level 4294967299.
$ pzstd -p 4294967297 -3 -f src -o src.pz2
Option -p: number of threads 4294967297 is too large
```

Those were the only two `parseUnsigned()` callers.

**Tests added** (`OptionsTest.cpp`):
- `BadCompressionLevel`: `-4294967299` must fail.
- `NumThreads`: `-p 4294967297` must fail, and `-p 4294967295` (UINT_MAX) still parses to `4294967295`.

**Commands and output.** googletest v1.15.2 (C++14) was cloned to `contrib/pzstd/googletest` and built with cmake. Its libraries land in `build/lib`, not the `build/googlemock/gtest` path the Makefile expects, hence the `GTEST_LIB` override.

```
git clone --depth 1 --branch v1.15.2 https://github.com/google/googletest contrib/pzstd/googletest
(mkdir -p contrib/pzstd/googletest/build && cd contrib/pzstd/googletest/build && cmake -DCMAKE_CXX_FLAGS="-std=c++14 -fPIC" .. && make)
cd contrib/pzstd
make pzstd tests GTEST_LIB="-L googletest/build/lib"
./test/OptionsTest
make check TESTFLAGS=--gtest_filter=-*ExtremelyLarge*
```

Fail-before (fix reverted, tests kept), `./test/OptionsTest`:
```
[ RUN      ] Options.NumThreads
...
test/OptionsTest.cpp:282: Failure
Expected equality of these values:
  Options::Status::Failure
    Which is: 4-byte object <01-00 00-00>
  options.parse(args.size(), args.data())
    Which is: 4-byte object <00-00 00-00>
[  FAILED  ] Options.NumThreads (0 ms)
[ RUN      ] Options.BadCompressionLevel
...
test/OptionsTest.cpp:306: Failure
Expected equality of these values:
  Options::Status::Failure
    Which is: 4-byte object <01-00 00-00>
  options.parse(args.size(), args.data())
    Which is: 4-byte object <00-00 00-00>
[  FAILED  ] Options.BadCompressionLevel (0 ms)
...
[  PASSED  ] 13 tests.
[  FAILED  ] 2 tests, listed below:
[  FAILED  ] Options.NumThreads
[  FAILED  ] Options.BadCompressionLevel
 2 FAILED TESTS
```

Pass-after:
- `./test/OptionsTest` printed `[  PASSED  ] 15 tests.`
- `make check` (all pzstd suites: Buffer, Range, ResourcePool, ScopeGuard, ThreadPool, WorkQueue, Options and Pzstd tests) exited 0, and every suite reported PASSED.
- The build adds no new warnings for `Options.cpp`.

Note: upstream CI doesn't run the pzstd gtest suites. CI only builds the `pzstd` binary: `make contrib` runs `make -C contrib/pzstd all`, and meson with `-Dbin_contrib=true` builds only the executable. So this test runs only locally (`make -C contrib/pzstd test-pzstd`).

**Competing PRs (all states):** grepped the unmerged PR diffs for changed lines with `parseUnsigned` and for any diff of `contrib/pzstd/Options.cpp`. Results:
- #4759 ("pzstd: add --stream-size option") **adds** a `parseUnsignedLL()` with the same unchecked pattern for a new option. It doesn't touch the existing overflow. If both land, the new function should get the same check.
- #1451, #2883 and #4134 touch other parts of `Options.cpp` (output name stem, help text, `remove_if`).
- #4603 and #4740 are mass deletions.

**No competing fix.**

**PR title:** `pzstd: reject numeric options that overflow unsigned`

**PR body draft:**

```
**What and why**

parseUnsigned() in contrib/pzstd/Options.cpp has no overflow check, so
out-of-range values for the compression level and -p wrap around modulo 2^32
and are accepted:

    pzstd -4294967299 file      # compresses at level 3
    pzstd -p 4294967297 file    # runs with 1 thread
    pzstd -p 4294967296 file    # "# of threads not specified and unable to
                                #  determine hardware concurrency."

This makes parseUnsigned() report an overflow, and option parsing then fails
with an error that names the value, which is what the zstd CLI does
(readU32FromCharChecked):

    Invalid compression level 4294967299.
    Option -p: number of threads 4294967297 is too large

Adds OptionsTest cases for an overflowing level and thread count, and checks
that UINT_MAX threads still parses. The two new failure cases fail without the
fix.

**Checklist**

- [x] I searched open pull requests and issues: this problem is not already being addressed.
- [x] Bug fix: it comes with a reproducer or a test that fails without the fix.
- [ ] Performance change: n/a
- [x] I stated below whether AI or other automated tools were used.

**Tools used**

An AI coding assistant (Claude Code) found the problem, wrote the change and the
tests. I reviewed the change and the test results.
```

---

## Fix 3: `ZSTD_getDictID_fromFrame()` reports a dictionary ID for skippable frames (regression in v1.5.7)

- **Branch:** `skippable-frame-dictid-zero`
- **Commit:** `17b198b0e7fe05391679447b9275a06a2fd0c450`
- **Files:** `lib/decompress/zstd_decompress.c` (+2 lines), `tests/fuzzer.c` (+12 lines)

**Bug.** Commit `a2ff6ea78` ("improve ZSTD_getFrameHeader on skippable frames", Dec 2024, first released in **v1.5.7**) made `ZSTD_getFrameHeader()` store a skippable frame's magic variant [0-15] in `ZSTD_FrameHeader.dictID`. zstd.h documents this: `/* for ZSTD_skippableFrame, contains the skippable magic variant [0-15] */`.

`ZSTD_getDictID_fromFrame()` returns `zfp.dictID` without checking `frameType`. So for a skippable frame with a non-zero variant, it claims that a dictionary with ID 1 to 15 is required. Its contract (zstd.h and the comment above it) is "Provides the dictID required to decompress the frame", with 0 meaning no dictionary or not a Zstandard frame. Before v1.5.7 it returned 0, because the header struct was zeroed and `dictID` was never set for skippable frames.

Reproducer:
```c
char buf[64];
size_t s = ZSTD_writeSkippableFrame(buf, sizeof(buf), "hello", 5, 7);
ZSTD_getDictID_fromFrame(buf, s);   /* returns 7, expected 0 */
```

**Fix.** `if (zfp.frameType == ZSTD_skippableFrame) return 0;` in `ZSTD_getDictID_fromFrame()`. I checked the other readers of a frame header's `dictID`:
- `ZSTD_decodeFrameHeader()` (dictID check, multi-DDict selection) and the `zstd --list` code in `programs/fileio.c` only see real zstd frames. Skippable frames are handled before them.
- `lib/legacy/zstd_v07.c` has no skippable variant in `dictID`.

So no other change is needed.

**Test.** New unit test in `tests/fuzzer.c`, "skippable frames don't require a dictionary". It writes a skippable frame for each of the 16 magic variants and checks that `ZSTD_getDictID_fromFrame()` returns 0.

**Commands and output**
```
make -C tests fuzzer
cd tests && ./fuzzer -v -i0 -s1
```

Fail-before (fix reverted, test kept), exit 1:
```
test157 : read/write a skippable frame : OK
test158 : read/write an empty skippable frame : OK
test159 : skippable frames don't require a dictionary : Error L2824 => FAILED 0 == ZSTD_getDictID_fromFrame(compressedBuffer, skippableSize)
```

Pass-after, exit 0:
```
test159 : skippable frames don't require a dictionary : OK
...
test335 : ZSTD_getFrameHeader on skippable frame : OK
...
0 fuzzer tests completed
```

Also run with the fix:
- `./zstreamtest -v -i0 -s1` (its dictID tests also use this function): exit 0.
- `./fuzzer -T20s -s7`: exit 0, 495 fuzzer tests completed.

**Competing PRs (all states):** grepped the unmerged PR diffs for hunks in `ZSTD_getDictID_fromFrame`, for changed lines with `zfp.frameType` or `zfp.dictID`, and for changed lines mentioning both skippable and dictID. Results:
- #3381 and #4665 only touch nearby docs and annotations in zstd.h.
- #4864 ("compress: separate dictionary IDs from error returns") calls the function in a new test but doesn't change it.
- #4391, #4592, #4664, #4679 and #4701 are gh-pages/website HTML.
- #4603 and #4740 are mass deletions.

**No competing fix.**

**PR title:** `decompress: ZSTD_getDictID_fromFrame() returns 0 for skippable frames`

**PR body draft:**

```
**What and why**

Since a2ff6ea78 ("improve ZSTD_getFrameHeader on skippable frames", in v1.5.7),
ZSTD_getFrameHeader() puts the magic variant [0-15] of a skippable frame in
ZSTD_FrameHeader.dictID, as documented in zstd.h.

ZSTD_getDictID_fromFrame() returns that field without checking the frame type,
so for a skippable frame written with a non-zero magic variant it now says that
a dictionary with ID 1-15 is required:

    size_t s = ZSTD_writeSkippableFrame(buf, sizeof(buf), "hello", 5, 7);
    ZSTD_getDictID_fromFrame(buf, s);   /* 7 since v1.5.7, 0 before */

Its documentation says it provides the dictID required to decompress the frame,
and a skippable frame needs no dictionary. A caller that picks a dictionary by
this ID would look for dictionary 1-15. This returns 0 for skippable frames
again. ZSTD_getFrameHeader() is unchanged.

Adds a unit test in tests/fuzzer.c that checks all 16 magic variants. It fails
without the fix.

**Checklist**

- [x] I searched open pull requests and issues: this problem is not already being addressed.
- [x] Bug fix: it comes with a reproducer or a test that fails without the fix.
- [ ] Performance change: n/a
- [x] I stated below whether AI or other automated tools were used.

**Tools used**

An AI coding assistant (Claude Code) found the problem, wrote the change and the
test. I reviewed the change and the test results.
```

---

## Candidates looked at and dropped

These are recorded so the work isn't repeated:

- **`ZSTD_decompressBound()` sum overflow:** already fixed by open PR #4832.
- **CLI levels above INT_MAX wrapping negative, and `readIntFromChar()`:** already covered by #4873.
- **`dibio.c` asserting `chunkSize <= SAMPLESIZE_MAX` for `--train --split=200K`:** only fires with `DEBUGLEVEL>=1` (lib `debug.h` assert). dibio already has several open PRs (#4617, #4618, #4708, ...). Skipped.
- **`--target-compressed-block-size` cast with `(int)` in `fileio.c`:** only wraps for values above 4 GiB. Too minor to send.
- **`printActualCParams()` strategy index:** it prints numbers only, so there is no out-of-bounds access.
- **Crowded areas:** dictBuilder (COVER/FASTCOVER/legacy), the seekable format and the DDict hashset code each already have several unmerged hardening PRs. They are poor targets for new fixes.
