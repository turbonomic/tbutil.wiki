NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Formatter Scripts

A number of commands display lists of data in a variety of formats, depending on the command line options used. Many of these commands allow you to write your own custom formatting logic in tbscript's JavaScript dialect. The script can then be used by specifying the `-s` option on the command line (but only for commands that support it).

For example: you could write a script called `vm-summary.js` and use it to format the output of the "[[list vms|list-vms]]" command using the syntax ...

```
tbutil list vms -s vm-summary.js
```

When this feature is used, the tbutil command collects all the data needed by making one or more Turbonomic API calls and optionally performs some basic pre-processing of the result. The tool then places the data into a JS object (which the script can reference using the `tree` variable) and calls the script. The script typically inspects the contents of `tree` and uses the `print...()` functions to output the data to screen. Alternatively, the script can use one of the `tbutil` plugins to write to other file types or systems (eg: MySQL. SqLite, Excel, XML, etc).

In the vast majority of cases, the `tree` object contains an array of JS object records, but there are small number of instances where `tree` is a single JS hash object.

Before writing your script, you will probably want to see what the data in `tree` looks like. Two ways of doing that are..

1. Using the `-j` option on the command line instead of `-s`.
2. Write a script to dump the `tree` object using the `printJson` JS function. The simplest form of such a script just needs to contain the single line: `printJson(tree)`.

When the formatter script finishes, it can use the JS `return` statement to indicate how the tool should exit. The actions taken depend on the data type returned, as follows..

| Type | Action |
| ---- | ------ |
| integer | exit with the specified system exit code. By convention: 0 means "ok", 1 means "warning" and 2 means "error". Other codes between 0 and 255 can be used. |
| string | the sting is printed to the standard output and the program exits with status 0. |
| object | the object is dumped in JSON format and the program exits with status 0. |
