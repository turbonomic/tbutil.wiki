# list users

**Usage:**

```
tbutil [{cred}] list [ad|local] users [-l|-j|-s ..|-y|-x ..] [-jsfilter ..]
```

Lists the users defined in Turbonomic.

The following [common formatting options](./common-options.md) are supported: `-l`, `-j`, `-s`, `-y`, `-x`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [filter script](./filter-scripts.md). Only the sub-set of users for which the function returns true are included in the listing.

**See also:**
[`create local user`](./create-local-user.md),
[`delete user`](./delete-user.md),
[`export user`](./export-user.md),
[`import user`](./import-user.md)
