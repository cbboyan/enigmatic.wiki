### Benchmark evaluation params

| param     | description | examples | type
| --------- | ----------- | -------- | ----
| `bid`     | [benchmark id](Benchmark-ID) | `"mizar40/all"` | `str`
| `pids`    | list of eprover strategies (protocols) to evaluate | `["mzr02"]` | `list` of `str`
| `ref`     | reference strategy for +/- summary | `mzr02` | `str`
| `ebinary`  | alternative eprover binary | `"eprover"` (default), `"/bin/enigmatic-eprover"` | `str`
| `eargs`    | additional eprover arguments | `"-s --training-examples=3 --free-numbers"` | `str`

### Model building params

| param     | description | examples | type
| --------- | ----------- | -------- | ----
| `features` | feature specifier string | `"C(l):G:T:P"`, `"C(l,x,s,a,h)"` | `str`
| `refs` | strategies to combine the model with | `["mzr02","mzr03"]` | `list` of `str`
| `dataname` | experiment name | `"ijcar20"`, `"second-loop"` | `str`
| `split` | train/test split ratio (_0<x<1_)| `0.1` | `float` or `False`
| `chunksize` | chunk size in bytes for training file split | `80*2**30` (80 GB ;-) | `int` or `None`

### Miscellaneous params

| param     | description | examples | type
| --------- | ----------- | -------- | ----
| `limit`   | resources limit (time, etc.) | `"T5"`, `"T10-G1000"` | `str`
| `cores`   | number of cores for parallel execution | `32` | `int`
| `debug`   | list of debugging flags | `["train","force","nozip"]` | `list` of `str`
| `options` | list of option flags | `["headless"]` | `list` of `str`
