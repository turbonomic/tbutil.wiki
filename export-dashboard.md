# export dashboard

**Usage:**

```
tbutil [{cred}] export dashboard [-j|-s ..|-y] [-by-name] {dashboard_id_or_name}
```

Exports the details of the dashboard identified by the `dashboard_id_or_name` to a JSON text that can be used with [`import dashboard`](./import-dashboard.md) to recreate it or copy to a different instance of Turbonomic. Use [`list dashboards`](./list-dashboards.md) to list the available dashboards and determine the ID of the one of interest.

If `-by-name` is used, then the exported dashboard should be identified by it's name instead of it's ID.

If any of the allowed [common formatting options](./common-options.md) are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using [`import dashboard`](./import-dashboard.md).

The supported formatting flags are `-j`, `-s` and `-y`.

**See also:**
[`delete dashboard`](./delete-dashboard.md),
[`import dashboard`](./import-dashboard.md),
[`list dashboards`](./list-dashboards.md)
