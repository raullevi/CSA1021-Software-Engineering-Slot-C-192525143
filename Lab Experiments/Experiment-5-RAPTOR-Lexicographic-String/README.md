# Experiment 5 — Lexicographically Smallest String by Swapping Two Characters using RAPTOR

**Student:** Rakul K
**Register number:** 192525143
**Course:** CSA1021 Software Engineering — Slot C
**Tool:** RAPTOR
**Course outcome:** CO1
**Source:** Updated CSA1021 laboratory manual body (index not used)

## Aim

To draw and validate a flowchart that, for a lower-case string, swaps all occurrences of two chosen characters at most once so that the lexicographically smallest obtainable string is produced.

## Method

Lexicographic order is dictionary order. Scan from the left for the first character that has a smaller character somewhere after it, then swap that character with the smallest such later character, replacing every occurrence in one left-to-right scan. If no character can be improved, make no swap.

Worked example: in `ccad`, the first `c` has a smaller `a` after it, so swap `c ↔ a` everywhere: `c→a`, `c→a`, `a→c`, `d` unchanged, giving **`aacd`**.

## Algorithm

1. Start.
2. Input `str`, `ch1` and `ch2` (worked example: `ccad`, `c`, `a`).
3. Initialise `i ← 1` and `n ← Length_Of(str)`; RAPTOR indexing starts at 1.
4. While `i ≤ n`: if `str[i] = ch1`, set `str[i] ← ch2`; else if `str[i] = ch2`, set `str[i] ← ch1`. The else-if prevents a changed character being changed straight back.
5. Increment `i` and repeat until every character has been examined once.
6. Output the modified string. End.

## Output

![Recreated flowchart output for character swapping](flowchart-character-swap.png)

> The figure above is a recreated flowchart output, not a RAPTOR screenshot.

| Input `str` | Swap | Output | Note |
| --- | --- | --- | --- |
| `ccad` | `c ↔ a` | `aacd` | Smallest obtainable |
| `ba` | `b ↔ a` | `ab` | Smallest obtainable |
| `abc` | `a ↔ c` | `cba` | Swap shown for validation; best choice is no swap |
| `dcba` | `d ↔ a` | `acbd` | Smallest obtainable |
| `aaaa` | `a ↔ b` | `bbbb` | Validation case |

## Result

The flowchart swaps all occurrences of the two chosen characters in one O(n) scan and was validated on five cases, including `ccad` with `c ↔ a` producing `aacd`, the lexicographically smallest obtainable string.

## Viva points

- **Lexicographic order:** dictionary order; the first differing character decides.
- **At most one swap:** one exchange of a single character pair, all occurrences together.
- **Character access in RAPTOR:** `str[i]`, indexing from 1.
- **Complexity:** O(n) for a string of length n.
- **If-else symbol:** Selection, with Yes and No branches.
