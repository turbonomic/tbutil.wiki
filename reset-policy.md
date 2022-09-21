NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# reset automation policy, reset all automation policies

**Usage:**

```
tbutil [{cred}] reset all automation policies [-v] [-d]
tbutil [{cred}] reset automation policy [-by-name] {policy_uuid_or_name}
```

Resets the identified policy to it's default configuration. The policy ID or name can be determined using "[[list automation policies|list-policies]]".

If the option `-by-name` is used, then the policy name (rather than it's ID) should be used as the argument.

The plural `all` variant resets all the existing default automation policies and deletes any existing custom automation policies.

The `-v` option instructs the tool to be verbose.

The `-d` option means that related now-redundant schedules will be deleted too.


**See also:**
"[[delete policy|delete-policy]]",
"[[export all policies|export-all-policies]]",
"[[export policy|export-policy]]",
"[[import policy|import-policy]]",
"[[list policies|list-policies]]",
"[[print policy changes|print-policy-changes]]"
