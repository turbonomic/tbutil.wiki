NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# put

**Usage:**

```
 tbutil [{cred}] put [-j|-s ..|-y] [-jsfilter ..] {path} < {json_body_file}
```

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of records for which the function returns true are output.

**See also:**
"[[delete|delete]]",
"[[get|get]]",
"[[post|post]]"
