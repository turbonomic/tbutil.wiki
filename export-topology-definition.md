NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# export topology definition, export topology definitions

**Usage:**

```  
tbutil [{cred}] export topology definition [-j|-s ..|-y] [-by-name] {definition_id_or_name}
tbutil [{cred}] export topology definitions [-v] {directory_name}
```

### The singular version ...

Exports the topolgy definition specified by it's name (if option `-by-name` is specified) or ID as a JSON document that is suitable for re-importing using the "[[import topology definition|import-topology-definition]]" command.

If any of the allowed [[common formatting options|common-options]] are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using "[[import topology definition|import-topology-definition]]".


### The plural version ...

Exports all custom templates to files in the named directory. The tool first creates the directory (which must not pre-exist). The option `-v` means that the export files contain the full template DTO rather than the simplified version. Files created using `-v` are NOT suitable for re-importing.

Note: it does not export system-generated or discovered templates.
