# export target

**Usage:**

```
tbutil [{cred}] export target [-j|-s ..|-y] [-ask-secrets] {target_id}
```

Prints a JSON document containing the definition of the target who's UUID is given as the argument, suitable for editting and/or re-importing using the [`import target`](./import-target.md) command.

Note:
- This command cannot be used against IWO.

If any of the allowed [common formatting options](./common-options.md) are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using [`import target`](./import-target.md).

The supported formatting flags are `-j`, `-s` and `-y` (see [common formatting options](./common-options.md))

Note: Turbonomic does not return the password for the target, so the resulting text needs to have a password added to it (encrypted) before it can be imported. You have three choices to answer this requirement:

1. Run `export target` with the `-ask-secrets` option, which causes it to prompt you for the passwords as it runs. The passwords you enter are added to the exported JSON body. You can also pipe the passwords in on the standard input instead of typing them by hand.
2. Use the `-ask-secrets` option with `import targets`, in which case the questions are asked when you import and do not need to be written to the file. You can also pipe the passwords in on the standard input instead of typing them by hand.
3. Use the [`crypt`](./crypt.md) command to patch the passwords in to the file after exporting and before importing.

See [`crypt`](./crypt.md) for more information.

**See also:**
[`crypt`](./crypt.md),
[`delete target`](./delete-target.md),
[`import target`](./import-target.md),
[`export targets`](./import-targets.md),
[`list targets`](./list-targets.md),
[`rediscover target`](./rediscover-target.md),
[`validate target`](./validate-target.md)
