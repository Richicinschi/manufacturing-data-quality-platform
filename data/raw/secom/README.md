# The SECOM data set

These files are not covered by this repository's MIT licence. They come from the UCI Machine Learning Repository, under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) licence (CC BY 4.0), which allows sharing and adapting them for any purpose with credit.

> McCann, M. & Johnston, A. (2008). SECOM [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C54305

- **Source:** https://archive.ics.uci.edu/dataset/179/secom
- **Changes:** none to the measurements and labels. `secom.data` and `secom_labels.data` are byte for byte the files in UCI's download. `secom.names`, UCI's description, differs only in its line endings.

| File | What it holds |
|---|---|
| `secom.data` | 1,567 rows, 590 measurements each, separated by spaces; a missing value is `NaN` |
| `secom_labels.data` | one line per row: `-1` for pass or `1` for fail, and the time of the test |
| `secom.names` | UCI's own description of the data set |
