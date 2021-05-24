# print license

***Usage:***

```
tbutil [{cred}] print license [-j|-s {script_file}|-y] [-days-left]
```

Print a JSON representation of the current license (note: this is **not** a suitable format for importing with [`import license`](./import-license.md)).

The command supports the following set of [common format_options](./common-options.md): `-j`, `-s` and `-y`.

The `-days-left` option prints an integer number which indicates the number of days remaining in the license or one of the following messages..

- "License has expired"
- "License is not valid"
- "No expirationDateTime in response from server"

**See also:**
[`delete license`](./delete-license.md),
[`import license`](./import-license.md),
[`list licenses`](./list-licenses.md)
