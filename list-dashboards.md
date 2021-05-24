# list dashboards

**Usage:**

```
tbutil [{cred}] list [custom] dashboards [-l|-j|-s ..|-y|-x ..] [-columns ..] [-jsfilter ..]
```

Lists the dashboards defined in the Turbonomic instance. If the `custom` keyword is specified, then the list is limited to custom dashboards only.

The following [common formatting options](common-options) are supported: `-l`, `-j`, `-s`, `-y`, `-x`, `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [filter script](filter-scripts). Only the sub-set of dashboards for which the function returns true are included in the listing.

**See also:**
[`delete dashboard`](delete-dashboard),
[`export dashboard`](export-dashboard),
[`import dashboard`](import-dashboard)
