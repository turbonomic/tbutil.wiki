# list related groups

**Usage:**

```
tbutil [{cred}] list [all] related groups [-l|-j|-s ..|-y|-x ..] [-columns ..] [-jsfilter ..] {entity_id}
```

Lists the groups that the specified entity is a member of. The entity may be a VM, host or any other entity type that can be grouped and must be specified by it's UUID.

If the `all` option not is specified then only "leaf" groups that contain the entity are listed. If `all` is specified, then the parent, grand parent, great gaand parent (etc) groups are listed.

If the `-jsfilter` option is specified then the tool loads and runs the specified [filter script](./filter-scripts.md). Only the sub-set of groups for which the function returns true are included in the listing.

**See also:**
[`create static group`](./create-static-group.md),
[`delete group`](./delete-group.md),
[`export group`](./export-group.md),
[`import group`](./import-group.md)
[`list groups`](./list-groups.md),
[`list group members`](./list-group-members.md)
