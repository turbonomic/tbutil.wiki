NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Introduction to TBScript

TbUtil can be used to run a pure JS script without the results of a pre-defined query being passed (as is the case with [formatter scripts](formatter-scripts)), but with direct access to the full set of Turbonomic API functions. The command line looks like this ...

```
$ tbutil [credentials] -s scriptfile.js argument argument2 .. 
```

If the "tbutil" binary is soft or hard-linked as "tbscript", you can also use the alternative command line:

```
$ tbscript [credentials] scriptfile.js argument argument2 .. 
```

On Linux and Darwin systems, if the script file starts with the line "#! /usr/bin/env tbscript" AND is in the path AND has execute permission, you can call it directly by name:

```
$ scriptfile.js argument argument2 .. 
```

If you need to specifiy credentials on the command line in this latter case you have to use the "-c" flag, like this...

```
$ scriptfile.js -c @demo arg1 arg2 ...
```

Scripts run in this way have access to a number of additional built-in functions and objects that are not available to JS formatter scripts. See [JS-ADDINS](JS-ADDINS) for details.

The script uses the connected "client" object to make all the API calls directly in JS code. For example, this script finds and lists the UUID and name of all entities of a specified class (this example can be found in the "examples" folder)..

```
#! /usr/bin/env tbscript

if (args.length != 1) {
  print("Usage is: findEntities.js {entityClass}")
  return 2
}

var opts = {
  q: "",
  types: args[0]
}
rtn = client.getSearchResults(opts)

var headers = [ "UUID", "Name "]
var rows = [ ]
for (var i = 0; i < rtn.length; i +=1) {
  rows.push([rtn[i].uuid, rtn[i].displayName])
}

if (rows.length == 0) {
  println("** No entities found **")
  return 1;
} else {
  rows.sort(function (a,b) {
    if (a[1] > b[1]) return 1
    if (a[1] < b[1]) return -1
    return 0
  })
  printTable(headers, rows)
  return 0;
}
```

## JS Language syntax extensions.

The "[Otto](Otto)" interpreter used by tbutil/tbscript is EcmaScript 5 compatible but we have added limited support for a handful of nice ES6 features too, these are..

* Template strings
* Fat Arrow functions
* Optional chaining

See [JsExtensions](JsExtensions) for details.


## Underscore library.

The version of [Otto](Otto) we use has version 1.4.4 of the JS Underscore library embedded.

Documentation is available [here](https://cdn.statically.io/gh/jashkenas/underscore/1.4.4/index.html).
