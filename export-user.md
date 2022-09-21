NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# export user, export users

**Usage:**

```
tbutil [{cred}] export user [-j|-s ..|-y] [-ask-secret] [-random-secret] [-secret ..] {user_name_or_uuid}
tbutil [{cred}] export [ad|local] users [-v] [-random-secret] [-get-password ..] {directory_name}
```

### The singular version...

Prints a JSON document containing the details required to import the user into another instance of Turbonomic.

`user_name_or_uuid` can either be the name or the UUID of the user being exported. You can use "[[list users|list-users]]" to find the relevant user UUID.

The options `-j`, `-s` or `-y` can be used to specify how the output is formatted (see "[[common formatting options|common-options]]"). If any of these is used, the output consists of the body returned by the API and is NOT suitable for re-importing using `import user`.

Note: Turbonomic does not return the password for the user. For local users; the resulting text needs to have a password added to it (encrypted) before it can be imported. See "[[crypt|crypt]]" for more information. Alternatively: you can use `-ask-secret` option to supply the password yourself interactively, or `-secret` to specifiy it on the command line. These options are ignored if the user is not a local user (ie: if it is an LDAP/AD one).

### The plural version...

Exports details of all (or just "AD" or "Local") users to files in the named directory. The directory is created by the command, and so must not pre-exist.

The system "`administrator`" local user will be excluded from the export.

Option `-v` causes the command to write the raw user DTO to the files - but this is **not** suitable for re-importing.

Option `-random-secret` causes a random, encrypted, password to be stored in the export files for all local users. This allows the users to be re-imported, albeit with a random password.

Option `-get-passwords` is used to identify a script that contains the JS code that returns a function that returns the clear-text password for the user who's user name is provided as an argument. This can be used to integrate with external password storage to determine the password required for **new** local users. The function takes two arguments: the REST API client handle and the user name. Here's a very trivial example (note the syntax for decalaring it)..

```
return function(c, u) {
    return ("password-for-"+(u.toUpperCase())).md5sum;
};

```

Note: for very good reasons, it is not possible to extract the actual local users' passwords and so there is no automated way to clone local users with their original passwords. You either need to clone them with random passwords (and then supply the real passwords using the UI), or add the passwords to the export files using the "[[crypt|crypt]]" subcommand.


**See also:**
"[[create local user|create-local-user]]",
"[[crypt|crypt]]",
"[[delete user|delete-user]]",
"[[import user|import-user]]",
"[[list users|list-users]]"
