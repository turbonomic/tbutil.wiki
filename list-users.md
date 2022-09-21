NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# list users

**Usage:**

```
tbutil [{cred}] list [ad|local] users [-l|-j|-s ..|-y|-x ..] [-jsfilter ..]
```

Lists the users defined in Turbonomic.

The following [[common formatting options|common-options]] are supported: `-l`, `-j`, `-s`, `-y`, `-x`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of users for which the function returns true are included in the listing.

**See also:**
"[[create local user|create-local-user]]",
"[[delete user|delete-user]]",
"[[export user|export-user]]",
"[[import user|import-user]]"
