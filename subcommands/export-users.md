# export users

**Usage**

```
tbutil [{cred}] export [ad|local] users [-v] [-random-secret] {directory_name}
```

Exports details of all (or just "AD" or "Local") users to files in the named directory. The directory is created by the command, and so must not pre-exist.

Option "-v" causes the command to write the full user DTO to the files - but this is **not** suitable for re-importing.

Option "-random-secret" causes a random, encrypted, password to be stored in the export files for all local users. This allows the users to be re-imported, albeit with a random password.

Note: for very good reasons, it is not possible to extract the actual local users' passwords and so there is no automated way to clone local users with their original passwords. You either need to clone them with random passwords (and then supply the real passwords using the UI), or add the passwords to the export files using the [`crypt`](./crypt.md) subcommand.
