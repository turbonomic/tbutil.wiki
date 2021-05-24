# delete policy

**Usage:**

```
tbutil [{cred}] delete automation policy [-d] [-by-name] {policy_id_or_name} ...
tbutil [{cred}] delete placement policy [-by-name] {policy_id_or_name} ...
tbutil [{cred}] delete custom placement policies [-v]
```

Delete the specified placement or automation policy by ID or name (if the `-by-name` option is used).

If you specify `-d` then any associated schedule will also be deleted if no other policies refer to it.

The `all` variant deletes all the existing placement policies. Option `-v` makes this verbose. See `reset policy` for the command to do something similar for autmation policies.

**See also:**
[`export all policies`](./export-all-policies.md),
[`export policy`](./export-policy.md),
[`import policy`](./import-policy.md),
[`list policies`](./list-policies.md),
[`print policy changes`](./print-policy-changes.md),
[`reset policy`](./reset-policy.md)

