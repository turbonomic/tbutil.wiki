NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# export scenario

**Usage:**

```
tbutil [{cred}] export scenario [-j|-s ..|-y] [-by-name] {scenario_id_or_name}
```

Prints a scenerio configuration as a JSON document which can be used for later re-importing into the same or a different Turbonomic instance using "[[import scenario|import-scenario]]".

Note that "scenario" is the internal name for a "plan". So this command is effectively "export plan".

Use "[[list scenarios|list-scenarios]]" to find the scenario name or ID to use on the command line.

If any of the allowed [[common formatting options|common-options]] are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using "[[import scenario|import-scenario]]".

The supported formatting flags are `-j`, `-s` and `-y` (see [[common formatting options|common-options]])

**See also:**
"[[delete scenario|delete-scenario]]",
"[[import scenario|import-scenario]]",
"[[list scenarios|list-scenarios]]"
