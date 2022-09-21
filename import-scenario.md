NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# import scenario

**Usage:**

```
tbutil [{cred}] import scenario [-run] [-stats] [-columns ..] [-json-stats] [-keep] [-trace] [-wait ..] {file_name}
```

Import and optionally run a scenario (aka: "plan") from a JSON file created by "[[export scenario|export-scenario]]".

| Option | Description |
| ------ | ----------- |
| `-run` | Run the plan after importing the scenario and wait for it to complete. |
| `-stats` | Report the resulting statistics when the plan is complete. |
| `-columns` | Select the columns to be displayed by the `stats` option. |
| `-json-stats` | Like `stats` but format the report as a JSON document. |
| `-keep` | Keep the scenario and market objects after a plan run has completed and the stats have been reported. |
| `-trace` | Show trace messages during the processing of the plan. |
| `-wait` | The number of seconds to wait for the plan to complete. Note: `tbutil` polls the status every 10 seconds. |

**See also:**
"[[delete scenario|delete-scenario]]",
"[[export scenario|export-scenario]]",
"[[import scenario|import-scenario]]",
"[[list scenarios|list-scenarios]]"
