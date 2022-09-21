NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# list supplychain

**Usage:**

```
tbutil [{cred}] list [hybrid|onprem|cloud] supplychain [-l|-j|-s ..|-y|-x ..] [-columns ..] [{scope_uuid}]
```

Lists the number of elements of the object types related to the specified scope, broken down by state. Here's an example output..

```
Type               Count  Active  Normal  Minor  Major  Critical
-----------------  -----  ------  ------  -----  -----  --------
Application           39      20      39      0      0         0
DataCenter             2       2       2      0      0         0
DesktopPool           10      10      10      0      0         0
DiskArray              5       4       5      0      0         0
DPod                   1       1       1      0      0         0
LogicalPool            1       1       1      0      0         0
Network                3       2       3      0      0         0
PhysicalMachine        5       5       4      0      0         1
Storage                3       2       2      0      0         1
StorageController      1       1       1      0      0         0
ViewPod                1       1       1      0      0         0
VirtualDataCenter     17      17      17      0      0         0
VirtualMachine        39      20      30      7      0         2
```

The `scope_uuid` can refer to any object that can be used to scope the UI including Markets, VMs, PMs, Clusters, VDCs, Targets (and more). If no `scope_uuid` is specified, then the command scope is set to the entire hybrid market.

You can use "[[list related|list-related]]" to list the objects in a particular class, related to a specified scope.

The command supports the following set of [[common formatting options|common-options]]: `-l`, `-j`, `-s`, `-y`, `-x` and `-columns`.

**See also:**
"[[list related|list-related]]"
