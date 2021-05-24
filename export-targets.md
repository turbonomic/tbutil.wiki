# export targets

**Usage:**

```
tbutil [{cred}] export [cloud|onprem] targets [-v] [-random-secrets] {directory_name}
```

Exports details of all (or "cloud" or "onprem") targets to the named directory in a format that is suitable for re-importing.

Notes:
- Derived targets are silently excluded.
- This command cannot be used against IWO.

Option "-v" causes the command to write the full target details (as returned by the API) to the files - but this is **not** suitable for re-importing.

Option "-random-secret" causes random, encrypted values to be used for all target secret fields (such as passwords). This allows the targets to be re-imported although they will fail validation. The administrator can then use the UI to supply the correct values. An alternative to this approach is to use the [`crypt`](crypt) sub command to add the real passwords (encrypted) to the files before importing.

**See also:**
[`crypt`](crypt),
[`delete target`](delete-target),
[`export targets`](import-targets),
[`import target`](import-target),
[`list targets`](list-targets),
[`rediscover target`](rediscover-target),
[`validate target`](validate-target)
