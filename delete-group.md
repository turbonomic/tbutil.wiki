# delete group

**Usage:**

```
tbutil [{cred}] delete [dynamic|static] group [-by-name] [-force] {group_id_or_name} ...
tbutil [{cred}] delete my groups [-v]
```

The singular variant deletes the groups which are specified using their UUIDs or (if the `-by-name` option is used) by their names.

The optional `type` may be "dynamic" or "static" to enforce that only groups of that type are deleted. If the UUID or name of a group that is not of the specified type is given, then an error is reported.

If option `-force` is used, then it is not an error for the identified groups not to exist.

The plural variant deletes all custom groups. Option `-v` causes the tool to be verbose about the actions it is taking.

**See also:**
[`create static group`](/turbonomic/tbutil/wiki/create-static-group.md),
[`export group`](export-group.md),
[`import group`](./import-group.md),
[`list groups`](./list-groups.md),
[`list group members`](./list-group-members.md),
[`list related groups`](./list-related-groups.md)
