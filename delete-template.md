NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# delete template, delete custom templates

**Usage:**

```
tbutil [{cred}] delete template [-force] [-by-name] {template_id_or_name} ...
tbutil [{cred}] delete custom templates [-v]
```

Deletes the templates identified by their IDs or names (if `-by-name` is specified) on the command line. You can find the IDs of the existing templates using "[[list templates|list-templates]]".

The plural variant of the command deletes ALL the custom templates (system-generated ones are left in place). The `-v` option can used to output verbose messages.

If option `-force` is used, then it is not an error for the identified templates not to exist.

**See also:**
"[[export template|export-template]]",
"[[import template|import-template]]",
"[[list templates|list-templates]]"
