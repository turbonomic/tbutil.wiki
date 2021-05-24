# list group members

**Usage:**

```
tbutil [{cred}] list group members [-l|-j|-s ..|-y|-x ..] [-columns ..] [-direct] [-jsfilter ..] {group_id_or_name}
```

**TODO**: add `-by-name` option.

List the members of a specified group. The parent group may be identified by UUID or name.

The following [common formatting options](./common-options.md) are supported: `-l`, `-j`, `-s`, `-y`, `-x`, `-columns`.

The option `-direct` filters the listing to include only those elements that are direct descendants of the specified group (these may include child groups). If this flag is omitted then the list includes all entiries in the tree below the specified group (child groups are not included).

If the `-jsfilter` option is specified then the tool loads and runs the specified [filter script](./filter-scripts.md). Only the sub-set of group members for which the function returns true are included in the listing.

**See also:**
[`create static group`](./create-static-group.md),
[`delete group`](./delete-group.md),
[`export group`](./export-group.md),
[`import group`](./import-group.md)
[`list groups`](./list-groups.md),
[`list related groups`](./list-related-groups.md)
