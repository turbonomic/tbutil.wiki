# import user

**Usage:**

```
tbutil [{cred}] import user [-create|-edit] [-dry-run] [-ask-secrets] [-secret ..] [-retain-secret] {file_name}
```

Creates a new user by importing details from a file that contains the output of the [`export user`](./export-user.md) command.

The name of the file is specified in the `file_name` argument.

The command line options are common to many `import` commands. See [common options](./common-options.md) for details.

The usual process for exporting and re-importing a user is as follows..

- Find the UUID of the user of interest in the Turbonomic instance in which it already exists.
    - Eg: `tbutil @instance1 ` [`list users`](./list-users.md) ` -l`
- Export the user, and save the details in a JSON format file
    - Eg: `tbutil @instance1 ` [`export user`](./export-user.md) ` 0NQoJNqEemds5DLjBIQ1w > user1.json`
- Add the encrypted password to the file
    -  Eg: `tbutil ` [`crypt`](./crypt.md) ` -user user1.json`
- Edit the file to make other changes if needed
    - Eg: `vi user1.json`
- Import into the target Turbonomic instance
    - Eg: `tbutil @instance2 ` [`import user`](./import-user.md) ` -create user1.json`

Altnatively, your can specify the password on the `import user` command line using the `-secret` option, or enter in interactively by using `-ask-secrets`. In both these cases, the password entered will override one held in the import file.

The `-retain-secret` option specifies that if the user is an existing local one, the password will not be changed even if a different one is stored in the import file.

The `-ask-secrets` and `-secret` options are only relevant for local users - they are ignored for LDAP/AD users.

**See also:**
[`create local user`](./create-local-user.md),
[`crypt`](./crypt.md),
[`delete user`](./delete-user.md),
[`export user`](./export-user.md),
[`list users`](./list-users.md)
