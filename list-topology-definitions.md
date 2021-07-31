# list topology definitions

**Usage:**

```
tbutil [{cred}] list topology definitions {format_options} [-jsfilter ..]
```

This command lists the configured topology definitions.

It supports the following set of [[common formatting options|common-options]]: `-l`, `-j`, `-s`, `-y`, `-x` and `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of topology definitions for which the function returns true are included in the listing.
