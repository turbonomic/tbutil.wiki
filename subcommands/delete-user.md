# delete user

**Usage:**

```
tbutil [{cred}] delete user [-force] [-by-name] {user_name_or_id}
```

Deletes the user identified by his/her name or ID (aka: UUID). Use the [`list users`](./list-users.md) command to find the known users and their IDs.

The `-by-name` flag indicates that the user name is provided instead of the UUID.

The `-force` flag means that an attempt to delete a non-existant user is NOT an error, and is silently ignored.

**See also:**
[`create local user`](./create-local-user.md),
[`export user`](./export-user.md),
[`import user`](./import-user.md),
[`list users`](./list-users.md)
