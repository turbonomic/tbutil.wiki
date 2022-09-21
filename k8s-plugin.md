NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Kubernetes Plugin for TBUtil

*Last updated: 22 Aug 2022*

---

A tbutil/tbscript plugin for interacting with Kubernetes.


## Connecting

```
var K = plugin("k8s-plugin");
var k8s = K.newClient();
```

## Exposed Methods

The plugin supports for the following primary methods..

* `k8s.get(uri)`
* `k8s.post(uri, body)`
* `k8s.put(uri, body)`
* `k8s.exec(obj)`

And the following helper methods..

* `getPods([namespace [, name]])`
* `getServices([namespace [, name]])`
* `getDeployments([namespace [, name]])`
* `getConfigmaps([namespace [, name]])`
* `getPVCs([namespace [, name]])`
* `getSecrets([namespace [, name]])`

All these functions (except for `exec`) return JS objects containing the parsed API return bodies. For details of the input body formats (for the `put` and `post` functions) and the returned data bodies, refer to the Kubernetes documentation.

### exec(obj)

This function is equivalent to the "`kubectl exec`" command except that terminal interaction (`-t` option) is not supported.

The argument to the function is a JS object which contains the following fields..

| Name      | Mandatory? | Description |
| --------- | ---------- | ----------- |
| ns        | yes        | Namespace name |
| pod       | yes        | POD name |
| container | yes        | Container name |
| command   | yes        | Command to be executed, specified as an array. The first entry is the program, the remainder are the arguments. |
| stdin     | no         | Name of standard input file. |
| stdinText | no         | The text to be passed on the standard input. |
| stdout    | no         | Name of standard output file or "@". |
| stderr    | no         | Name of standard error file or "@". |

Notes:

Only one of `stdin` and `stdinText` can be specified.

At least one of `stdin`/`stdinText`, `stdout` and `stderr` must be specified.

If `stdout` or `stderr` is specified then the output (or error) is written to the specified file. If either of these fields contains the string "@", then the output (or error) is returned in the `stdout` (or `stderr`) field of the returned object.

The `stdin`, `stdout` and `stderr` file names refer to files on the local system.
