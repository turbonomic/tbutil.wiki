# export scenario

**Usage:**

```
tbutil [{cred}] export scenario [-j|-s ..|-y] [-by-name] {scenario_id_or_name}
```

Prints a scenerio configuration as a JSON document which can be used for later re-importing into the same or a different Turbonomic instance using [`import scenario`](./import-scenario.md).

Note that "scenario" is the internal name for a "plan". So this command is effectively "export plan".

Use [`list scenarios`](./list-scenarios.md) to find the scenario name or ID to use on the command line.

If any of the allowed [common formatting options](./common-options.md) are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using [`import scenario`](./import-scenario.md).

The supported formatting flags are `-j`, `-s` and `-y` (see [common formatting options](./common-options.md))

**See also:**
[`delete scenario`](./delete-scenario.md),
[`import scenario`](./import-scenario.md),
[`list scenarios`](./list-scenarios.md)
