# export policy

**Usage:**

```
 tbutil [{cred}] export automation policy [-j|-s ..|-y] [-by-name] [-src ..] [-defaults] {policy_uuid_or_name}
 tbutil [{cred}] export placement policy [-j|-s ..|-y] [-by-name] [-src ..] {policy_id_or_name}
```

Exports the specified placement or automation policy by printing a JSON document that can be used to re-import the same policy using "[[import policy`|import-policy]]. The policy can be specified by name or ID, which can be discovered using [[`list policies|list-policies]]".

If any of the allowed [[common formatting options|common-options]] are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using "[[import policy|import-policy]]".

The supported formatting flags are `-j`, `-s` and `-y` (see [[common formatting options|common-options]])

The `-src` option can be used to read policy data in from the specified json file (which has been created using the "[[list policies|list-policies]]" command with the `-j` option).

The `-defaults` option causes the exported data to contain the default values for the policy rather than the actual ones.

**See also:**
"[[delete policy|delete-policy]]",
"[[export all policies|export-all-policies]]",
"[[import policy|import-policy]]",
"[[list policies|list-policies]]",
"[[print policy changes|print-policy-changes]]",
"[[reset policy|reset-policy]]"

