NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# import policy, import policies

**Usage:**

```
tbutil [{cred}] import automation policies [-clean] [-disable-actions] {directory_name}
tbutil [{cred}] import automation policy [-j] [-create|-edit] [-reset-defaults] {file_name}
tbutil [{cred}] import placement policies [-clean] {directory_name}
tbutil [{cred}] import placement policy [-j] [-create|-edit] {file_name}
```

The plural vesions of these commands import all the policies of the specified type from the name directory. The directory in question should have been created using `export all ... policies` against a Turbonomic instance running the same release of software (or at least: where the policy DTO is the same).

The `-clean` flag causes all policies not listed in the directory to be deleted or (in the case of default automation policies) to be reset to the default values.

The single versions of the commands import a single policy. `-create` or `-edit` can be used to mandate that the policy does not pre-exist (`-create`) or does (`-edit`).

The `-reset-defaults` flag resets ALL fields in the policy to their default values BEFORE applying the subset of values specified in the import file.

If `-disable-actions` is specified, then the global "disable all actions" flag in the defaults/Global policy is set as part of the process.


**See also:**
"[[delete policy|delete-policy]]",
"[[export all policies|export-all-policies]]",
"[[export policy|export-policy]]",
"[[list policies|list-policies]]",
"[[print policy changes|print-policy-changes]]",
"[[reset policy|reset-policy]]"
