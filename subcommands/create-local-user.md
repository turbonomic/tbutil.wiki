# create local user

**Usage:**

```
tbutil [{cred}] create local user {user_name} {role} {password}
```

Creates the named local user (which must not already exist).

The `role` must be one of the recognised Turbonomic user roles, namely:

- administrator
- advisor
- automator
- deployer
- observer

Example:

```
tbutil @my_instance create local user mickey advisor "good boyY plut0!"
```

The tool displays the JSON description of the new user. Note that the fields in the returned JSON may not be the same for all releases (for example: XL does not return an UUID whereas v6 does).

**See also:**
[`delete user`](./delete-user.md),
[`export user`](./export-user.md),
[`import user`](./import-user.md),
[`list users`](./list-users.md)
