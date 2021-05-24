# delete scenario

**Usage:**

```
tbutil [{cred}] delete scenario {scenario_id} ...
```

Deletes the specified plan scenarios, the IDs of which can be found using [`list markets`](./list-markets.md) or [`list scenarios`](./list-markets.md).

**Note:** it is better practice to use [`delete market`](./delete-market.md) to delete the plan market and related scenarios than to use this command (except, maybe, where some scenario garbage collection is needed).

**See also:**
[`delete scenario`](./delete-scenario.md),
[`export scenario`](./export-scenario.md),
[`import scenario`](./import-scenario.md),
[`list scenarios`](./list-scenarios.md)
