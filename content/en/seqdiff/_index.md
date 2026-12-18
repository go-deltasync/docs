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
| `Patience` | unique-key anchors, Myers between anchors | fast on long sequences; `Script.Exact` says whether it is minimal |
| `Align` | Needleman-Wunsch 1970 costs, Hirschberg 1975 linear space | minimal-cost global alignment with caller costs for substitution, insertion, deletion |
| `Verify`, `Apply` | | check a script against its inputs; replay it |

## Bounds {#bounds}

`Options.MaxD` is exact: a pair whose edit distance is at most `MaxD` succeeds
and is never degraded. A pair above it returns `ErrLimit`, or with
`Options.Degrade` replaces the unresolved range by delete-then-insert (valid,
not minimal, `Exact == false`). `Options.MaxCells` caps the work of `Align`.
Lengths beyond 2^31-8 give `ErrTooLarge`, so nothing wraps on a 32-bit `int`;
CI runs the suite with `GOARCH=386` to witness it.

## How it is checked {#how-it-is-checked}

Tests compare every script with brute-force dynamic programming: `Myers` costs
the LCS distance, `Align` equals `levenshtein.Distance` on strings, and
`Apply(script, a)` yields `b`. An exhaustive and a randomised oracle cover the
`MaxD` and `Degrade` properties. `FuzzMyers` runs all three algorithms with a
committed corpus. Statement coverage is 100 %, and the guards are mutation
tested (every deleted guard makes a test fail).

## Speed {#speed}

Measured on one core against GNU `diff --minimal` on line diffs, `Myers` is
faster on small edits and 1.4x-3.4x slower on larger ones; closing that gap is
tracked in the repository's issue tracker. It is 1.6x-25x faster than
`hexops/gotextdiff`. The table and method are in the repository's
`bench/RESULTS.txt`.

## Where it comes from {#where-it-comes-from}

E. W. Myers, "An O(ND) Difference Algorithm and Its Variations", Algorithmica
1(2), 1986; D. S. Hirschberg, CACM 18(6), 1975; S. B. Needleman and C. D.
Wunsch, J. Mol. Biol. 48, 1970. It lives in this organisation next to
[rdiff]({{< relref "../rdiff/_index.md" >}}) and [vcdiff]({{< relref "../vcdiff/_index.md" >}}),
which also work on what differs between two versions. First consumer: go-tex,
for glyph, line and trace diffs of its PDFs against pdflatex's.
