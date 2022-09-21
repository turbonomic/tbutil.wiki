NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# list dashboards

**Usage:**

```
tbutil [{cred}] list [all] dashboards [-l|-j|-s ..|-y|-x ..] [-columns ..] [-jsfilter ..] [-from-db]
```

Lists the dashboards defined in the Turbonomic instance. If the `all` keyword is not specified, then the list is limited to custom dashboards only.

The following [[common formatting options|common-options]] are supported: `-l`, `-j`, `-s`, `-y`, `-x`, `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of dashboards for which the function returns true are included in the listing.

If the `-from-db` option is specified, then dashboards belonging to all users can be listed by accessing the definitions contained in the instance's MySQL database.

**See also:**
"[[delete dashboard|delete-dashboard]]",
"[[export dashboard|export-dashboard]]",
"[[import dashboard|import-dashboard]]"
