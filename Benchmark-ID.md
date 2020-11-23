(also `bid`) is the directory with benchmark problems relative to the current working directory (or the directory in environment variable `ATPY_BENCHMARKS`).

#### Notes

+ every **regular** file (not directory, not hidden) in the directory must be a TPTP problem
+ directories are **not** checked recursively 
+ `bids` can contain `/`

#### Examples

+ `problems`
+ `tptp/SYN`
+ `mizar40/all`
+ `mizar40/all/tenth`