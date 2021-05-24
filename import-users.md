# import users

Usage:

```
tbutil [{cred}] import users {directory_name}
```

This command imports the user defitions held in the named directory, which should typically have been created with the [`export users`](./export-users.md) sub command.

Note that, for safety, the `administrator` user will be skipped if he/she is included in the directory contents.

The passwords of any local users that already exist will be unchanged (even if a different password is specified in the relevant import file). Passwords of local users that do not exist before the command is run will take the value held (encrypted) in the import file. New local users MUST have a password specified in the import file (even if it's a random one).
