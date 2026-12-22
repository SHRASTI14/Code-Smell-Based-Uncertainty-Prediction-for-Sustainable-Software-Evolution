# Dataset notes

The notebook uses the supplied Excel workbooks in this directory. For ArgoUML and Ant, it filters each workbook's `Long format` sheet for the corresponding project. For Cassandra, it reads the smell-wise entropy values from `Sheet2` and computes total entropy as the sum of the five smell contributions.

Expected common input columns after loading: `Project`, `Version`, `Version order`, `Code smell`, `Count`, and `Shannon entropy`. Each project release has five code-smell category rows and one `Total` row. Cassandra count values are not included in the notebook's converted input because count values are not used in entropy forecasting.

| Project | Releases | Source workbook |
|---|---:|---|
| ArgoUML | 13 | `ArgoUML.xlsx` |
| Ant | 10 | `Ant.xlsx` |
| Cassandra | 8 | `Cassandra.xlsx` |

Code-smell categories: Complex Class, Class Data Should be Private, God Class, Long Method, and Spaghetti Code.
