NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# delete user

**Usage:**

```
tbutil [{cred}] delete user [-force] [-by-name] {user_name_or_id}
```

Deletes the user identified by his/her name or ID (aka: UUID). Use the "[[list users|list-users]]" command to find the known users and their IDs.

The `-by-name` flag indicates that the user name is provided instead of the UUID.

The `-force` flag means that an attempt to delete a non-existant user is NOT an error, and is silently ignored.

**See also:**
"[[create local user|create-local-user]]",
"[[export user|export-user]]",
"[[import user|import-user]]",
"[[list users|list-users]]"
