NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# list related groups

**Usage:**

```
tbutil [{cred}] list [all] related groups [-l|-j|-s ..|-y|-x ..] [-columns ..] [-jsfilter ..] {entity_id}
```

Lists the groups that the specified entity is a member of. The entity may be a VM, host or any other entity type that can be grouped and must be specified by it's UUID.

If the `all` option not is specified then only "leaf" groups that contain the entity are listed. If `all` is specified, then the parent, grand parent, great gaand parent (etc) groups are listed.

This command supports the following set of [[common formatting options|common-options]]: `-l`, `-j`, `-s`, `-y`, `-x` and `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of groups for which the function returns true are included in the listing.

**See also:**
"[[create static group|create-static-group]]",
"[[delete group|delete-group]]",
"[[export group|export-group]]",
"[[import group|import-group]]"
"[[list groups|list-groups]]",
"[[list group members|list-group-members]]"
