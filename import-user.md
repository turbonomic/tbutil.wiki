NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# import user, import users

**Usage:**

```
tbutil [{cred}] import user [-create|-edit] [-ask-secrets] [-secret ..] [-retain-secret] {file_name}
tbutil [{cred}] import users [-clean] {directory_name}
```

### The singular version ...

Creates a new user by importing details from a file that contains the output of the "[[export user|export-user]]" command.

The name of the file is specified in the `file_name` argument.

A number of the command line options are common to many `import` commands. See [[common formatting options|common-options]] for details.

The usual process for exporting and re-importing a user is as follows..

- Find the UUID of the user of interest in the Turbonomic instance in which it already exists.
    - Eg: `tbutil @instance1 ` "[[list users|list-users]]" ` -l`
- Export the user, and save the details in a JSON format file
    - Eg: `tbutil @instance1 ` "[[export user|export-user]]" ` 0NQoJNqEemds5DLjBIQ1w > user1.json`
- Add the encrypted password to the file
    -  Eg: `tbutil ` "[[crypt|crypt]]" ` -user user1.json`
- Edit the file to make other changes if needed
    - Eg: `vi user1.json`
- Import into the target Turbonomic instance
    - Eg: `tbutil @instance2 ` "[[import user|import-user]]" ` -create user1.json`

Altnatively, your can specify the password on the `import user` command line using the `-secret` option, or enter it interactively by using `-ask-secrets`. In both these cases, the password entered will override one held in the import file.

The `-retain-secret` option specifies that if the user is an existing local one, the password will not be changed even if a different one is stored in the import file. The option is ignored for new local users.

The `-ask-secrets`, `-secret` and `-retain-secret` options are only relevant for local users - they are silently ignored for LDAP/AD users.


### The plural version ...

This command imports the user defitions held in the named directory, which should typically have been created with the "[[export users|export-users]]" sub command.

Note that, for safety, the `administrator` user will be skipped if he/she is included in the directory contents.

The passwords of any local users that already exist will be unchanged (even if a different password is specified in the relevant import file). Passwords of local users that do not exist before the command is run will take the value held (encrypted) in the import file. New local users MUST have a password specified in the import file (even if it's a random one).

If the `-clean` flag is specified, then any users that exist in Turbonomic but dont exist in the import directory will be deleted (except for `administrator`).


**See also:**
"[[create local user|create-local-user]]",
"[[crypt|crypt]]",
"[[delete user|delete-user]]",
"[[export user|export-user]]",
"[[list users|list-users]]"
