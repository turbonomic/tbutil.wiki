# delete target

**Usage:**

```
tbutil [{cred}] delete target [-force] [-by-name] {target_id_or_name} ...
```

Deletes the targets identified by their IDs or names (if `-by-name` is specified) on the command line. You can find the IDs of the existing targets using [`list targets`](./list-targets.md).

If option `-force` is used, then it is not an error for the identified targets not to exist.

**See also:**
[`crypt`](./crypt.md),
[`export target`](./export-target.md),
[`export targets`](./export-targets.md),
[`import target`](./import-target.md),
[`list targets`](./list-targets.md),
[`rediscover target`](./rediscover-target.md),
[`validate target`](./validate-target.md)
