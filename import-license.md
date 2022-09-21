NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# import license

**Usage:**

```
tbutil [{cred}] import license [-dry-run] [-replace-all] {license_file.xml}
```

Imports a license from the specified XML file.

The `-dry-run` option can be used to cause the command to report actions that **would** be taken and check the validity of the license without actually making any changes.

The `-replace-all` option causes the command to delete **all** existing licenses before applying the new one.

**See also:**
"[[delete license|delete-license]]",
"[[list licenses|list-licenses]]",
"[[print license|print-license]]"
