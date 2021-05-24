# list vms

**Usage:**

```
tbutil [{cred}] list [{state}] [{environment}] vms {formatting_options} [-aspects] [-jsfilter ..] [-q {regexp}] [-scope ..] [-show-targets]
```

Lists the Virtual Machines known to Turbonomic.

The following [common formatting options](./common-options.md) are supported: `-l`, `-j`, `-s`, `-y`, `-x`, `-columns`.

If the `-jsfilter` option is specified then the tool loads and runs the specified [filter script](./filter-scripts.md). Only the sub-set of VMs for which the function returns true are included in the listing.

If the `-q` option is specified it can be used to limit the VMs returned by the API to those who's names match the regular expression.

The {state} filters the listing as follows ..

| State | Meaning |
| ----- | ------- |
| &nbsp; | No state filter is apply if none is specified. Both IDLE and ACTIVE VMs are listed. |
| idle | Limit the list to VMs that are flagged as IDLE. |
| active | Limit the list to VMs that are flagged as ACTIVE. |

The {enironment} filters the listing as follows ..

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
