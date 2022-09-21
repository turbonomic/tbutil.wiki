NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# list clusters

**Usage:**

```
tbutil [{cred}] list clusters [-l|-j|-s ..|-y|-x ..] [-columns ..] [-jsfilter ..]
```

This command lists the clusters known to the Turbonomic instance.

The following set of [[common formatting options|common-options]] are supported: `-l`, `-j`, `-s`, `-y`, `-x` and `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of clusters for which the function returns true are included in the listing.
