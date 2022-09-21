NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# print license

***Usage:***

```
tbutil [{cred}] print license [-j|-s {script_file}|-y] [-days-left]
```

Print a JSON representation of the current license (note: this is **not** a suitable format for importing with "[[import license|import-license]]").

The command supports the following set of [[common formatting options|common-options]]: `-j`, `-s` and `-y`.

The `-days-left` option prints an integer number which indicates the number of days remaining in the license or one of the following messages..

- "License has expired"
- "License is not valid"
- "No expirationDateTime in response from server"

**See also:**
"[[delete license|delete-license]]",
"[[import license|import-license]]",
"[[list licenses|list-licenses]]"
