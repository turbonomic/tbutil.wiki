# export all policies

**Usage:**

```
 tbutil [{cred}] export [all] automation policies [-v] {directory_name}
 tbutil [{cred}] export [all] placement policies [-v] {directory_name}
```

These commands create the specified directory (which must not already exist) and record the exported details of the policies in files in there. The directory is suitable for importing using the "[[import all policies|import-all-policies]]" commands.

The `-v` option causes the export files to contain the full, unmodified DTO structures for the policies. These files are NOT suitable for re-importing.

**See also:**
"[[delete policy|delete-policy]]",
"[[export policy|export-policy]]",
"[[import policy|import-policy]]",
"[[list policies|list-policies]]",
"[[print policy changes|print-policy-changes]]",
"[[reset policy|reset-policy]]"

