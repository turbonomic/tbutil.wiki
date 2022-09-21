NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# upgrade credentials

**Usage:**

```
tbutil upgrade credentials
```

Changes the way passwords are stored in the .tbutilrc file to give better security than provided by 1.0 and 1.1 versions of the tool. Once updated, the file cannot be copied and used on other platforms even if their host names are the same (which was a short-coming of the earlier method).

Note that once upgraded, the passords cannot be used by the earlier tbutil releases that relied on the older approach (1.0 and 1.1). If you need to use an earlier version then you can reverse the upgrading by running the "[[downgrade credentials|downgrade-credentials]]" sub command.

**See also:**
"[[save credentials|save-credentials]]",
"[[downgrade credentials|downgrade-credentials]]"
