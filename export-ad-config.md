NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# export ad config

**Usage:**

```
tbutil [{cred}] export ad config [-j|-s ..|-y]
```

Exports the active directory configuration as a JSON document that is suitable for re-importing using the "[[import ad config|import-ad-config]]" command.

If any of the allowed [[common formatting options|common-options]] are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using "[[import ad config|import-ad-config]]".

The supported formatting flags are `-j`, `-s` and `-y` (see [[common formatting options|common-options]])

**See also:**
"[[import ad config|import-ad-config]]",
"[[export ad group|export-group]]",
"[[import ad group|import-group]]"
