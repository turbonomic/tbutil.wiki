NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Filter scripts

If the `-jsfilter` option is supported and specified for a sub command, then the tool loads the named JS script (which must be written in tbscript-compatible JavaScript and define a function called 'include') and runs its `include()` function for each list entry. Only the sub-set of entries for which the function returns true will be included in the listing.

Here's an example filter script for the "list groups" command that causes it to list only CLOUD groups who's display names start with "VM"...

```
function include(group) {
	return group.environmentType === "CLOUD" && group.displayName.hasPrefix("VM");
}
```

If the file "cloud-vms.js" contains the above script, you can use it to filter the output of "list groups" as follows...

```
tbutil list groups -l -jsfilter cloud-vms.js
```

You can also specify a simple JS expression instead of a script file name by wrapping it in brackets. In this case, the expression is evaluated as if it were part of the following script..

```
function include($) {
   return ( YOUR_EXPRESSION_HERE );
}
```

Here's an example of using this feature to list VMs with the word "chris" in their names..

```
tbutil list vms -l -jsfilter '($.displayName.match(/chris/i))'
```
