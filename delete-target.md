NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# delete target

**Usage:**

```
tbutil [{cred}] delete target [-force] [-by-name] {target_id_or_name} ...
```

Deletes the targets identified by their IDs or names (if `-by-name` is specified) on the command line. You can find the IDs of the existing targets using "[[list targets|list-targets]]".

If option `-force` is used, then it is not an error for the identified targets not to exist.

**See also:**
"[[crypt|crypt]]",
"[[export target|export-target]]",
"[[export targets|export-targets]]",
"[[import target|import-target]]",
"[[list targets|list-targets]]",
"[[rediscover target|rediscover-target]]",
"[[validate target|validate-target]]"
