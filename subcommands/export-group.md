# export group

**Usage:**

```
tbutil [{cred}] export dynamic|static group [-j|-s ..|-y] [-by-name] [-indirect] {group_id_or_name}
tbutil [{cred}] export my groups [-v] {directory_name}
```

The singular variant exports a specified group by printing a JSON document containing all the details required to recreate it. You would normally use the shells output redirection syntax to save this to a file for later importing.

If any of the allowed [common formatting options](./common-options.md) are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using [`import group`](./import-group.md).

If `-indirect` is specified when exporting a static group, then the export includes the entities in any child groups of the specified group.

The supported formatting flags are `-j` and `-y` for both variants of the command, and `-s` for the "static" version only (see [common formatting options](./common-options.md)).

The plural variant exports all custom groups to the specified directory (which must not pre-exist). The `-v` option causes the export files to contain the full DTO rather than the contracted version that is otherwise created (which renders them unsuitable for re-importing).

**See also:**
[`create static group`](./create-static-group.md),
[`delete group`](./delete-group.md),
[`import group`](./import-group.md),
[`list groups`](./list-groups.md),
[`list group members`](./list-group-members.md),
[`list related groups`](./list-related-groups.md)
