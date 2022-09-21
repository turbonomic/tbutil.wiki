NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# import template, import templates

**Usage:**

```
tbutil [{cred}] import template [-j] [-create|-edit] {file_name}
tbutil [{cred}] import templates [-clean] {directory_name}
```

The singular variant of this command imports a template from the specified file. The file should be the output of an "[[export template|export-template]]" command run. If `-create` is specified, then the template must not pre-exist. If `-edit` is specified, then it must pre-exist.

The `-j` flag causes the commit to display the entire returned DTO rather than just the uuid of the imported template.

The plural variant imports all the templates described in files in the specified directory (which should have been created using `export templates`). The `-clean` options causes the tool to delete any custom templates that are not referenced in any of the import files.

Note: system-generated templates cannot be imported or overwritten, and not deleted when `-clean` is used.

**See also:**
"[[delete template|delete-template]]",
"[[export template|export-template]]",
"[[list templates|list-templates]]"
