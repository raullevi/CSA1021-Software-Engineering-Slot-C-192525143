# Experiment 4 — Flowchart to Find the Length of a String using RAPTOR

**Student:** Rakul K
**Register number:** 192525143
**Course:** CSA1021 Software Engineering — Slot C
**Tool:** RAPTOR
**Course outcome:** CO1
**Source:** Updated CSA1021 laboratory manual body (index not used)

## Aim

To draw and validate a flowchart that reads a string, calculates the total number of characters in it and displays the result.

## Algorithm

1. Start.
2. Input `str` with the prompt "Enter a String:".
3. Assign `length ← Length_Of(str)`.
4. Output "Total Number of Characters =" followed by `length`.
5. End.

`Length_Of(str)` counts every character, including spaces and punctuation.

## Output

![Recreated flowchart output for string length](flowchart-string-length.png)

> The figure above is a recreated flowchart output, not a RAPTOR screenshot.

| Test | Input `str` | Output |
| --- | --- | --- |
| 1 | `SoftwareEngineering` | Total Number of Characters = 19 |
| 2 | `Rakul` | Total Number of Characters = 5 |
| 3 | `AI ML` | Total Number of Characters = 5 |
| 4 | (empty) | Total Number of Characters = 0 |

Verification: "Software" (8) + "Engineering" (11) = **19**. The `AI ML` case confirms the space is counted.

## Result

The flowchart reads a string, applies `Length_Of` and displays the character count correctly for all test inputs, including `SoftwareEngineering → 19`.

## Viva points

- **RAPTOR:** a flowchart-based visual programming environment for designing and executing algorithms.
- **String length function:** `Length_Of(str)`.
- **Immutable string:** its contents cannot be altered after creation; any change produces a new string.
- **Basic RAPTOR symbols:** Assignment, Call, Input, Output, Selection and Loop.
