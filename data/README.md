# Dataset notes

The notebook requires an Excel workbook with a `Long format` sheet and the columns:

`Project, Version, Version order, Code smell, Count, Shannon entropy`

## Supplied workbooks

| Workbook | Sheet details | Use |
|---|---|---|
| `Ant.xlsx` | Complete `Long format` table for ArgoUML, Ant, and Cassandra | Valid notebook input |
| `ArgoUML.xlsx` | Identical complete `Long format` table for all three projects | Valid notebook input |
| `Cassandra.xlsx` | `Long format` contains Cassandra's eight Total rows; `Sheet2` contains five smell-specific entropy series | Supplementary workbook |

The `Long format` sheets in `Ant.xlsx` and `ArgoUML.xlsx` are identical. Each of the 31 project releases has one row for each of the five code-smell categories and one `Total` row, giving 186 rows overall.

The standalone Cassandra workbook's `Sheet2` has one row per smell and one column per Cassandra release. The complete smell-specific Cassandra values are already included in the combined long-format data in `Ant.xlsx` and `ArgoUML.xlsx`; the standalone Cassandra workbook is therefore supplementary to the notebook input.

## Code-smell categories

- Complex Class
- Class Data Should be Private
- God Class
- Long Method
- Spaghetti Code

## Placement

Place either `Ant.xlsx` or `ArgoUML.xlsx` in this directory. The notebook searches for `data/Ant.xlsx` first and then `data/ArgoUML.xlsx`.
