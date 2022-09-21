NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# parse template

This command reads an GOLang template file from its standard input and writes the result to its standard output.

For a description of the GOLang template syntax, see : https://golang.org/pkg/text/template/

Syntax:

```
tbutil parse template [-c] [-f {filename}] < input-file > output-file
```

The `-c` option causes any comments (with a "//" prefix) and blank lines to be stripped from the output.

The `-f` option allows custom functions to be loaded from the specified TbScript file. The file must contain a "return" statement, returing an object of functions. Note: for reasons of [Otto](Otto) JavaScript internals, functions should use "self" where you'd expect "this" to work. Here's an example script that implements a
couple of useful functions ..

```javascript
return {
	sort: function(list) {
		var rtn = _.deepClone(list);
		rtn.sort();
		return rtn;
	},

	trimPrefix: function(str, prefix) {
		return str.trimPrefix(prefix);
	}
};
```

Environment variables are also available to the template as fields. For example, the following will be replaced by the contents of the system PATH variable.

```
{{ .PATH }}
```

In addition to the functions described in the web page linked above and those you add using the `-f` option, the following custom functions are also available to the template source..

| Function | Description |
| -------- | ----------- |
| add | Returns the sum of all its arguments. |
| arg | Returns the command line argument with the specified index number. |
| eval | Performs a JavaScript evaluation of the expression specified as the argument, and returns the result. |
| getenv   | Returns the value of the environment variable named in its argument. |
| loadJson | Reads and parses the JSON file specified in the argument, and returns the contents as an object structure. |
| lower | Returns the contents of the argument, converted to lower case. |
| mult | Returns the result of multiplying all the arguments together. |
| readfile | Returns the contents of the file whose name is given in the argument. |
| replace | Returns the result of replacing all occurences of the second argument in the value of the first with the third. |
| shell | Executes the shell command specified in the argument and returns the text it writes to its standard output (trimmed of leading and trailing spaces). |
| split | Splits the value of the first agument into all substrings using the delimiter in the second argument. The resulting string array is returned. |
| sprintf | Formats according to a format specifier and returns the resulting string. (see https://golang.org/pkg/fmt/#Sprintf for details) |
| strcat | Returns the result of concatinating all the arguments. |
| trim | Returns the contents of the string argument to remove leading and trailing white spaces. |
| upper | Returns the contents of the argument, converted to upper case. |
| which | Finds the file specified in the argument by searching the system PATH and returns the path of found file. |
