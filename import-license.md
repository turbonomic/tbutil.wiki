# import license

**Usage:**

```
tbutil [{cred}] import license [-dry-run] [-replace-all] {license-file.xml}
```

Imports a license from the specified XML file.

The `-dry-run` option can be used to cause the command to report actions that **would** be taken and check the validity of the license without actually making any changes.

The `-replace-all` option causes the command to delete **all** existing licenses before applying the new one.

**See also:**
[`delete license`](./delete-license.md),
[`list licenses`](./list-licenses.md),
[`print license`](./print-license.md)
