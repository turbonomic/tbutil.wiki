# post

**Usage:**

```
tbutil [{cred}] post [-j|-s ..|-y] [-jsfilter ..] {path} < {json_body_file}
```

If the `-jsfilter` option is specified then the tool loads and runs the specified [filter script](./filter-scripts.md). Only the sub-set of records for which the function returns true are output.

**See also:**
[`delete`](./delete.md),
[`get`](./get.md),
[`put`](./put.md)
