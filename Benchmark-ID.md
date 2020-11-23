(also `bid`) is the directory with benchmark TPTP problems.

The directory should be relative to the current working directory (or to the directory in environment variable `ATPY_BENCHMARKS`).

#### Notes

+ every **regular** file (not directory, not hidden) in the directory must be a TPTP problem
+ directories are **not** saerched recursively 
+ `bids` can contain `/` which is substituted by `+` when translating to a file name within Enigmatic data hierarchy.

#### Examples

+ `benchmark`
+ `tptp/SYN`
+ `mizar40/all`
+ `mizar40/all/tenth`