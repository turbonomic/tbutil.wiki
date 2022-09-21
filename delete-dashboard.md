NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# delete dashboard

**Usage:**

```
tbutil [{cred}] delete dashboard [-by-name] [-from-db] {dashboard_id_or_name} ...
```

Deletes a dashboard, identified by it's id or (if `-by-name` is specfied) name. Use the "[[list dashboards|list-dashboards]]" command to find the ID of the dashboard of interest.

If `-from-db` is specified, the dashboard is removed directly from the MySQL DB table. This allows an administrator to remove dashboards he/she does not own but TbUtil's database credentials must be known in order for this to work.


**See also**:
"[[export dashboard|export-dashboard]]",
"[[import dashboard|import-dashboard]]",
"[[list dashboards|list-dashboards]]"
