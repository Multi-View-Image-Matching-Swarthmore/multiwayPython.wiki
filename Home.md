Welcome to the multiwayPython wiki!

<u>Pipeline

1. Load Data
2. [Pairwise Matching](https://github.com/Multi-View-Image-Matching-Swarthmore/multiwayPython/wiki/Pairwise-Matching) `pMatch`
   * [`rungraphMatchBatch`](https://github.com/Multi-View-Image-Matching-Swarthmore/multiwayPython/wiki/Pairwise-Matching#pairwise-matching)
3. Construct Coordinate Matrix `C`
4. [Multi-Object Matching](https://github.com/Multi-View-Image-Matching-Swarthmore/multiwayPython/wiki/Multi%E2%80%90Object-Matching) `jMatch`, `jmInfo`, `tInfo`
   * [`runJointMatch`](https://github.com/Multi-View-Image-Matching-Swarthmore/multiwayPython/wiki/Multi%E2%80%90Object-Matching#runjointmatch)
5. [Evaluation](https://github.com/Multi-View-Image-Matching-Swarthmore/multiwayPython/wiki/Evaluation)
   * `X1`, `X2`, `X0`
   * `evalMMatch(X1, X0)`
   * `evalMMatch(X2, X0)`

**Inputs**: TBD

**Outputs**: Overlap, Precision, Recall