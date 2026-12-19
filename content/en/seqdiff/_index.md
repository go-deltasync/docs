---
title: "seqdiff"
weight: 120
---

# seqdiff {#seqdiff}

Edit scripts for any sequence, as a pure-Go generic library (Go 1.27, no
dependencies, `CGO_ENABLED=0`). Where a distance function says *how far apart*
two sequences are, seqdiff says *what to do*: a list of `Equal`, `Insert`,
`Delete` and `Substitute` operations with indices into both inputs.

Repository: [github.com/go-deltasync/seqdiff](https://github.com/go-deltasync/seqdiff)

```bash
go get github.com/go-deltasync/seqdiff@v0.1.0
```

## Use {#use}

```go
s, err := seqdiff.Myers(a, b, func(x, y Glyph) bool { return x.Near(y, 0.01) }, nil)
if err != nil {
    // seqdiff.ErrLimit, ErrTooLarge ...
}
for _, op := range s.Ops {
    fmt.Println(op.Kind, op.A, op.B)
}
```

Equality is a caller-supplied function, so elements need not be `comparable`:
a glyph match with a tolerance works.

| Function | Algorithm | Result |
| --- | --- | --- |
| `Myers` | Myers 1986 O(ND), linear-space middle snake | minimal insert/delete script |
| `MyersKeyed` | `Myers` over int32 key classes, after dropping elements with no counterpart | same minimal script as `Myers`; needs a comparable key (exact equality) |
| `Patience` | unique-key anchors, Myers between anchors | fast on long sequences; `Script.Exact` says whether it is minimal |
| `Align` | Needleman-Wunsch 1970 costs, Hirschberg 1975 linear space | minimal-cost global alignment with caller costs for substitution, insertion, deletion |
| `Verify`, `Apply` | | check a script against its inputs; replay it |

## Bounds {#bounds}

`Options.MaxD` is exact: a pair whose edit distance is at most `MaxD` succeeds
and is never degraded. A pair above it returns `ErrLimit`, or with
`Options.Degrade` replaces the unresolved range by delete-then-insert (valid,
not minimal, `Exact == false`). `Options.MaxCells` caps the work of `Align`.
A combined length `len(a)+len(b)` beyond 2^31-8 gives `ErrTooLarge`, and so
does `Align` when either length alone is beyond 2^30-8, so nothing wraps on a
32-bit `int`;
CI runs the suite with `GOARCH=386` to witness it.

## How it is checked {#how-it-is-checked}

Tests compare every script with brute-force dynamic programming: `Myers` costs
the LCS distance, `Align` equals `levenshtein.Distance` on strings, and
`Apply(script, a)` yields `b`. An exhaustive and a randomised oracle cover the
`MaxD` and `Degrade` properties. `FuzzMyers` runs all three algorithms with a
committed corpus. Statement coverage is 100 %, and the guards are mutation
tested (every deleted guard makes a test fail).

## Speed {#speed}

GNU `diff` is a benchmark reference only: seqdiff reads and writes no diff or
patch format. Measured on one core (milliseconds; medians of 3 rounds for `Myers` and `MyersKeyed`, of 5
for GNU; GNU timed as a whole process) on line diffs, `Myers` is slower than GNU `diff --minimal` on
four cases of five. `MyersKeyed` (a key function instead of an equality
function: keys are interned to int32 and elements with no counterpart in the
other side are dropped before the search, which keeps the script minimal)
is slower on two:

| case | Myers | MyersKeyed | GNU `--minimal` | Myers / GNU | MyersKeyed / GNU |
|---|---|---|---|---|---|
| server.go, 2 % edits | 0.58 | 1.18 | 1.45 | 0.40 | 0.81 |
| server.go, 20 % edits | 7.95 | 1.35 | 3.63 | 2.19 | 0.37 |
| rewriteAMD64.go, 1 % edits | 29.4 | 23.6 | 21.3 | 1.38 | 1.11 |
| random, 5k lines over 4 distinct | 117.4 | 83.1 | 35.4 | 3.32 | 2.35 |
| unrelated, 3k + 3k | 74.2 | 0.93 | 22.3 | 3.33 | 0.04 |

`Myers` stays faster when the inputs barely differ (interning costs about
0.6 ms on 4k lines). GNU applies no discard and no heuristic under
`--minimal` (diffutils 3.10, `src/analyze.c:235`, `lib/diffseq.h:283`), so the
remaining gap on the rewriteAMD64.go and random-4-symbol rows is a constant factor of the same exact
algorithm, not a minimality trade. Closing it is tracked in
[seqdiff#2](https://github.com/go-deltasync/seqdiff/issues/2). Both are
faster than `hexops/gotextdiff` (`Myers` 1.5x-25x, `MyersKeyed` 2.2x-170x). The method and raw numbers are in the
repository's `bench/RESULTS.txt`.

## Where it comes from {#where-it-comes-from}

E. W. Myers, "An O(ND) Difference Algorithm and Its Variations", Algorithmica
1(2), 1986; D. S. Hirschberg, CACM 18(6), 1975; S. B. Needleman and C. D.
Wunsch, J. Mol. Biol. 48, 1970. It lives in this organisation next to
[rdiff]({{< relref "../rdiff/_index.md" >}}) and [vcdiff]({{< relref "../vcdiff/_index.md" >}}),
which also work on what differs between two versions. First consumer: go-tex,
for glyph, line and trace diffs of its PDFs against pdflatex's.
