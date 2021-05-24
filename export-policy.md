# export policy

**Usage:**

```
 tbutil [{cred}] export automation policy [-j|-s ..|-y] [-by-name] [-src ..] [-defaults] {policy_uuid_or_name}
 tbutil [{cred}] export placement policy [-j|-s ..|-y] [-by-name] [-src ..] {policy_id_or_name}
```

Exports the specified placement or automation policy by printing a JSON document that can be used to re-import the same policy using [`import policy`](./import-policy.md). The policy can be specified by name or ID, which can be discovered using [`list policies`](./list-policies.md).

If any of the allowed [common formatting options](./common-options.md) are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using [`import policy`](./import-policy.md).

The supported formatting flags are `-j`, `-s` and `-y` (see [common formatting options](./common-options.md))

The `-src` option can be used to read policy data in from the specified json file (which has been created using the [`list policies`](./list-policies.md) command with the `-j` option).

The `-defaults` option causes the exported data to contain the default values for the policy rather than the actual ones.

**See also:**
[`delete policy`](./delete-policy.md),
[`export all policies`](./export-all-policies.md),
[`import policy`](./import-policy.md),
[`list policies`](./list-policies.md),
[`print policy changes`](./print-policy-changes.md),
[`reset policy`](./reset-policy.md)

