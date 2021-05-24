# create static group

The "create static group" command can be called using one of three different syntaxes...

```
tbutil [{cred}] create static group [-j] [-edit|-create] {name} {member_type} -u {member_id ...}
```

or

```
tbutil [{cred}] create static group [-j] [-edit|-create] {name} {member_type} -f {uuid_file}
```

or

```
tbutil [{cred}] create static group [-j] [-edit|-create] [-ignore-case] [-active-only] [-cache] {name} {member_type} -F {displayName_file}
```

In the first usage (with the "`-u`" option), the list of UUIDs of the objects to form the group
are specified on the command line. You can create an empty group by listing no member_ids.

In the second (with the "`-f`" option), the list of member UUIDs is read from the file which
may either be a text file with one UUID per line or a JSON array of UUID strings.

In the third (with the "`-F`" option), the list of member display names is read from the file
which may either be a text file with one name per line or a JSON array of names.
NOTE: This is by far the SLOWEST option because it needs to retrieve the full list of ALL
entities of the give type in order to be able to map names to UUIDs before creating the group.

The `-ignore-case` option causes the search for members by name to be done in a case-insenstive
manner. Without this option, member names in the file must match the display names in Turbonomic
exactly.

If the `-active-only` option is used in the third syntax, then any entities that are found that have
a state other than "ACTIVE" will be omitted. Note that not all classes of entity differentiate
between active and idle - meaning that using this option for classes that dont will result in an
empty group being created.

The `-edit` option indicates that the group must already exist, and the list of members is to be
updated. The `-create` option indicates that the group must NOT exist and that it is to be created
from scratch. If neither of these options is specified then the group will be created if it does
not exist, or updated if it does (retaining it's UUID)

The "`name`" is the display name to be given to the new group.

The "`member_type`" is the class of object to form the new group. For example the
string "VirtualMachine" is a commonly used one.

The "`member_id`"s are the UUIDs of the objects to form the new group.

The "`uuid_file`" or "`displayName_file`" is the name of a pure text or JSON file, or the
special value "-", in which case the input is read from stdin.


**See also:**
[`delete group`](./delete-group.md),
[`export group`](./export-group.md),
[`import group`](./import-group.md),
[`list groups`](./list-groups.md),
[`list group members`](./list-group-members.md),
[`list related groups`](./list-related-groups.md)
