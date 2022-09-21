NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# export smtp config

**Usage:**

```
tbutil [{cred}] export smtp config [-j|-s ..|-y]
```

Prints the SMTP (Simple Mail Transport Protocol) configuration from a Turbonomic instance. The printed output is formatted as a JSON document that can be re-imported using "[[import smtp config|import-smtp-config]]".

If any of the allowed [[common formatting options|common-options]] are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using "[[import smtp config|import-smtp-config]]".

The supported formatting flags are `-j`, `-s` and `-y` (see [[common formatting options|common-options]])

**See also:**
"[[import smtp config|import-smtp-config]]",
