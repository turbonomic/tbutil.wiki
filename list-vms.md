# list vms

**Usage:**

```
tbutil [{cred}] list [active|idle] [hybrid|cloud|aws|azure|gcp|onprem] vms [-l|-j|-s ..|-y|-x ..] [-columns ..] [-aspects] [-jsfilter ..] [-q ..] [-scope ..] [-show-targets] [-show-tiers]
```

Lists the Virtual Machines known to Turbonomic.

The following [[common formatting options|common-options]] are supported: `-l`, `-j`, `-s`, `-y`, `-x`, `-columns`.

The `-aspects` option instructs the command to run some additional queries and output the following columns...

| Column      | Meaning |
| ----------- | ------- |
| UUID        | The unique ID of the object. |
| Name        | The VM's name |
| OS          | The operating system running on the VM .|
| Num VCPUs   | The number of VCPUs used by the VM. |
| IP          | The IP addresses (comma-delimited list) hosted on the VM. |
| Environment | The environment that the VM exists on (ONPREM or CLOUD). |
| State       | The state of the VM (IDLE or ACTIVE) |
| Severity    | The severity of the worst-case action associated with the VM. |
| RI%         | The percentage RI coverage. |

If `-aspects` is not specified, the following columns are output...

| Column      | Meaning |
| ----------- | ------- |
| UUID        | The unique ID of the object. |
| Name        | The VM's name |
| Environment | The environment that the VM exists on (ONPREM or CLOUD). |
| State       | The state of the VM (IDLE or ACTIVE) |
| Severity    | The severity of the worst-case action associated with the VM. |
| Internal ID | The unique ID by which the target knows the VM. |


If the `-jsfilter` option is specified then the tool loads and runs the specified [[filter script|filter-scripts]]. Only the sub-set of VMs for which the function returns true are included in the listing.

If the `-q` option is specified it can be used to limit the VMs returned by the API to those who's names match the regular expression.

The `-scope` option can be used to specified the UUID of a scope object (eg: a group) to limit the VMs listed to just that scope.

The `-show-targets` option can be used to include a column in the listing that gives the name of target that manages each VM.

The `-show-tiers` option can be used to include a column in the listing that gives the cloud tier name of for the VM. This cant be used with the "onprem" option.

The command's output can be filtered by state..

| State | Meaning |
| ----- | ------- |
| &nbsp; | No state filter is applied if none is specified. Both IDLE and ACTIVE VMs are listed. |
| idle | Limit the list to VMs that are flagged as IDLE. |
| active | Limit the list to VMs that are flagged as ACTIVE. |

And/Or it can be filtered by environment or provider type..

- hybrid
- cloud
- aws
- azure
- gcp
- onprem

Examples:

```
tbutil list active vms -l
tbutil list vms -l -aspects
tbutil @inst01 list vms -x vms.xlsx
tbutil list idle cloud vms -s myscript.js
```
