# list vms

**Usage:**

```
tbutil [{cred}] list [active|idle] [hybrid|cloud|onprem] vms [-l|-j|-s ..|-y|-x ..] [-columns ..] [-aspects] [-jsfilter ..] [-q ..] [-scope ..] [-show-targets]
```

Lists the Virtual Machines known to Turbonomic.

The following [[common formatting options|common-options]] are supported: `-l`, `-j`, `-s`, `-y`, `-x`, `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of VMs for which the function returns true are included in the listing.

If the `-q` option is specified it can be used to limit the VMs returned by the API to those who's names match the regular expression.

The command's output can be filtered by state..

| State | Meaning |
| ----- | ------- |
| &nbsp; | No state filter is apply if none is specified. Both IDLE and ACTIVE VMs are listed. |
| idle | Limit the list to VMs that are flagged as IDLE. |
| active | Limit the list to VMs that are flagged as ACTIVE. |

And/Or it can be filtered by environment type..

| Environment | Meaning |
| ----------- | ------- |
| &nbsp; | |
| hybrid | |
| cloud | |
| onprem | |

Examples:

```
tbutil list active vms -l
tbutil @inst01 list vms -x vms.xlsx
tbutil list idle cloud vms -s myscript.js
```
