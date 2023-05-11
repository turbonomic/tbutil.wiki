# ChromeDP Plugin for TBUtil

*Last updated: 20 Apr 2023*

---

TbUtil plugin for driving a headless Chrome instance. It exposes a subset of the functions available in the GOLang 
module "[chromedp](https://github.com/chromedp/chromedp)".

The plugin is designed to support features for driving the Turbonomic UI and extract information from it, but it can be used to control other web applications with care.

This document does not attempt to describe the underlying module itself but details the exposed features and nuances introduced by the plugin. The main differences lie in the fact that the plugin is used in JavaScript scripts whereas the module is written for GOLang.

## Initialisation

```javascript
var p = plugin("chromedp-plugin");
p.open(width, height [, client]);
p.verbose(boolean_flag);
```

The `plugin` function is used to load the plugin and return an object reference from which its methods can be accessed.

The `open` method must be the first to be called after loading the plugin, and defines the dimensions of the virtual screen used by the headless chrome instance and (optionally) the credentials to be used. The `width` and `height` must be specified in pixels. If the `client` argument is used it can either be the client handle for an instance or a string starting with "@" (in which case the client described in the tbutil credential store with that key is used). This allows the `sendKeys` function to send the user name or password configured for the client.

The `verbose` method is optional and sets the level of verbosity. If the flag is set to `true` then all plugin methods, URLs visited and console output is printed to the standard error file handle.

If the env variable `CHROMEDP_SHOW_TIMES` is set to true (and `verbose` is true), then action timing information will be output to stderr.


## Selectors

Many of the methods use a selector and an options list. The options are specified as an array of strings and indicate how the selector is to be interpreted. The table below lists the supported options, the equivalent GOLang option (which you should refer to for detailed documentation) and comments about plugin-specific nuances.

| Option Name | GOLang option                                                            | Comments                                                 |
| ----------- |--------------------------------------------------------------------------|----------------------------------------------------------|
| byQuery     | [ByQuery](https://pkg.go.dev/github.com/chromedp/chromedp#ByQuery)       | Uses [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) |
| byQueryAll  | [ByQueryAll](https://pkg.go.dev/github.com/chromedp/chromedp#ByQueryAll) | Uses [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) |
| byId        | [ById](https://pkg.go.dev/github.com/chromedp/chromedp#ById)             | -                                                        |
| bySearch    | [BySearch](https://pkg.go.dev/github.com/chromedp/chromedp#BySearch)     | -                                                        |
| byJSPath    | [ByJSPath](https://pkg.go.dev/github.com/chromedp/chromedp#ByJSPath)     | -                                                        |
| byNodeID    | [ByNodeID](https://pkg.go.dev/github.com/chromedp/chromedp#ByNodeID)     | The selector must be specified as a single integer number |

Note: you should only specify ONE of the "by..."" options. "ByQueryAll" is the default (NB: this is different from 
the GO library which uses "BySearch" as the default).

## Query options

In addition to the selector options described above, you can also specify options to indicate what state should be waited for before returning. The table below lists these and the equivalent GOLang option (which you should refer to for detailed documentation)..

| Option Name    | GOLang option                                                                    | Comment                                                                                                                                 |
|----------------|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| nodeReady      | [NodeReady](https://pkg.go.dev/github.com/chromedp/chromedp#NodeReady)           | -                                                                                                                                       |
| nodeVisible    | [NodeVisible](https://pkg.go.dev/github.com/chromedp/chromedp#NodeVisible)       | -                                                                                                                                       |
| nodeNotVisible | [NodeNotVisible](https://pkg.go.dev/github.com/chromedp/chromedp#NodeNotVisible) | -                                                                                                                                       |
| nodeEnabled    | [NodeEnabled](https://pkg.go.dev/github.com/chromedp/chromedp#NodeEnabled)       | -                                                                                                                                       |
| nodeSelected   | [NodeSelected](https://pkg.go.dev/github.com/chromedp/chromedp#NodeSelected)     | -                                                                                                                                       |
| nodeNotPresent | [NodeNotPresent](https://pkg.go.dev/github.com/chromedp/chromedp#NodeNotPresent) | -                                                                                                                                       |
| atLeast        | [AtLeast](https://pkg.go.dev/github.com/chromedp/chromedp#AtLeast)               | See the `atLeast(n)` method                                                                                                             |
| fromNode       | [FromNode](https://pkg.go.dev/github.com/chromedp/chromedp#FromNode)             | See the `fromNode(nodeId)` method                                                                                                       |
| cacheNodes     | -                                                                                | Make an in-plugin cache of the nodes returned for later use with the `fromNode()` option - this only works with the `nodes()` function. |
| quiet          | -                                                                                | Dont print the name name of the step being executed, even if verbose mode is turned on.                                                 |

Note: you should only specify ONE of the "node..." options. "NodeReady" is the default.

### atLeast(count)

The `atLeast` method returns an option that causes at least the specified number of nodes to be matched. Not specifiying this is equivalent to setting it to 1. Note that a value of 0 is allowed, and will match even if no nodes are found.

Example:

```javascript
var headers = p.nodes("h1", [ "byQueryAll", p.atLeast(2) ]);
```

### cacheNodes / fromNode(nodeID)

The `"cacheNodes"` option is a string that tells the `nodes` function to cache the matching nodes so that they can 
be used in the `fromNode` function in a subsequent call.

The `fromNode` function returns an option to start the query from the specified root. Note that this does not work with 
all match types and is usually best used with "byQuery" or "byQueryAll" options.

Example:

```javascript
var tables = p.nodes("table", [ "byQueryAll", "cacheNodes" ]);
var table1rows = p.nodes("tr", [ "byQueryAll", p.fromNode(tables[0].nodeID) ]);

```

A call to `nodes` with no `cacheNodes` option clears the cache. Calls with the `cacheNodes` option set augments any existing cache with the newly mached node details. Other plugin methods (such as `get` dont change the cache contents).


## Exposed methods

The plugin exposes the following methods to the script. These should be called using the syntax..

```javascript
p.methodName(arguments);

```

where `p` is the reference returned by the `plugin` function - as above.


### attributeValue(selector, name [, options])

If `name` is null, then a map of all attributes is returned, otherwise just the named attribute.


### blur(selection [, options])

An element query action that unfocuses (blurs) the first element node matching the selector.

Equilvant to the GOLang [Blur](https://pkg.go.dev/github.com/chromedp/chromedp#Blur) function.


### callFunction(selection, jsFunction [, jsArgs [, options]])

Executes the jsFunction (must be a JS function), passing the jsArgs to it. The `selection` and `options` identify a DOM object that will be the "this" for the function call.

The function must include a return value (which cannot be `null` or `undefined`).

Example:

```javaScript
var rtn = p.callFunction("html", "function (mesg) { console.log(mesg); return true; }", [ "hello world"]);

```

This resolves to the GOLang [CallFunctionOn](https://pkg.go.dev/github.com/chromedp/cdproto/runtime#CallFunctionOn) function.

If the function has a name, then that name will be included in the verbose output message (if verbose mode is enabled). For example:

```
function waiting() { .... }
```

### clear(selection [, options])

An element query action that clears the values of any input/textarea element nodes matching the selector.

Equilvant to the GOLang [Clear](https://pkg.go.dev/github.com/chromedp/chromedp#Clear) function.


### click(selector [, options [, doubleClick]])

Equivalent to the GLang "[Click](https://pkg.go.dev/github.com/chromedp/chromedp#Click)"
or "[DoubleClick](https://pkg.go.dev/github.com/chromedp/chromedp#DoubleClick)"
function (depending on the value of the `doubleClick` 
boolean).

Example:

```javascript
p.click("button", [], false);

```


### focus(selection [, options])

An element query action that focuses the first element node matching the selector.

Equilvant to the GOLang [Focus](https://pkg.go.dev/github.com/chromedp/chromedp#Focus) function.


### get(selector, what [, options])

Allows a number of different data about a node to be returned. The value of `what` selects the data type as follows..

| What          | GOLang Function                                                                | Comments          |
|---------------|--------------------------------------------------------------------------------|-------------------|
| innerHtml     | [InnerHtml](https://pkg.go.dev/github.com/chromedp/chromedp#InnerHTML)         | returns a string  |
| outerHtml     | [OuterHtml](https://pkg.go.dev/github.com/chromedp/chromedp#OuterHTML)         | returns a string  |
| text          | [Text](https://pkg.go.dev/github.com/chromedp/chromedp#Text)                   | returns a string  |
| textContent   | [TextContent](https://pkg.go.dev/github.com/chromedp/chromedp#TextContent)     | returns a string  |
| value         | [Value](https://pkg.go.dev/github.com/chromedp/chromedp#Value)                 | returns a string  |
| dimensions    | [Dimensions](https://pkg.go.dev/github.com/chromedp/chromedp#Dimensions)       | returns an object |
| computedStyle | [ComputedStyle](https://pkg.go.dev/github.com/chromedp/chromedp#ComputedStyle) | returns an object |
| attributes    | [Attributes](https://pkg.go.dev/github.com/chromedp/chromedp#Attributes)       | returns an object |

Example:

```javascript
var pageTitle = p.get("head title", "innerHtml");

```


### ignoreWarning( [pattern] )

This is not a standard chromedp method.

This function configures the plugin to ignore any warning or error messages written to the chrome console that match the regex 
pattern specified. Each call to this function appends to the list of ignored messages unless the pattern argument is 
omitted (or contains an empty string) in which case the list is wiped.


### javascriptAttribute(selector, attr [, options])

An element query action that retrieves the Javascript attribute for the first element node matching the selector.

Equivalent to the GOLang "[JavascriptAttribute](https://pkg.go.dev/github.com/chromedp/chromedp#JavascriptAttribute) function.


### navigate(url[, logPatternSpec])

Eqivalent to the GOLang method "[Navigate](https://pkg.go.dev/github.com/chromedp/chromedp#Navigate)"

Example:

```javascript
p.navigate("https://10.11.12.13/");
```

The following additional special `url` strings are handled..

| URL      | Description                                                                                                      |
|----------|------------------------------------------------------------------------------------------------------------------|
| @back    | equivalent to the "[NavigateBack](https://pkg.go.dev/github.com/chromedp/chromedp#NavigateBack)" function.       |
| @forward | equivalent to the "[NavigateForward](https://pkg.go.dev/github.com/chromedp/chromedp#NavigateForward)" function. |
| @reload  | equivalent to the "[Reload](https://pkg.go.dev/github.com/chromedp/chromedp#Reload)" function.                   |

If `logPatternSpec` is specified, it provides a set of rules used to inspect the log strings printed by the page to help determine whether the page has finished loading. Each rule consists of a pattern and a flag which are used by the `waitQuiet` method to set it's internal `logCompleted` flag. The following example works for many Turbonomic UI pages..

```javascript
p.navigate(url, [
   { pattern: "^INFO: => Event took [0-9.]+ sec for [1-9][0-9]* API requests to complete", flag: true },
   { pattern: "^REQUEST\\(\\d+\\): [A-Z]+ https://[^/]+/api/v\\d+/", flag: false }
]);
```

See `waitComplete` for more details of how the logPatternSpec is used.

If the environment variable `CHROMEDP_DUMP_REQUESTS` is set then all requests will be logged to the named file.

### nodeIDs(selector [, options])

Equivalent to the GOLang "[NodeIDs](https://pkg.go.dev/github.com/chromedp/chromedp#NodeIDs)" function.

Returns a list of integer numbers.

Example:

```javascript
var nodeIDList = p.nodeIDs("button");

```

### nodes(selector [, options] )

Equivalent to the GOLang "[Nodes](https://pkg.go.dev/github.com/chromedp/chromedp#Nodes)" function.

Returns a list of cdp.Node objects, converted to a JavaScript object. This does not include any class functions 
or hidden fields.

Example:

```javascript
var nodeList = p.nodes("input");

```

If the `cacheNodes` option is used, the returned nodes are cached by their nodeIDs in a lookup-table in the plugin for
later use in the `fromNode` option. In this case, the existing cache is augmented with the newly identified nodes.
If "`cacheNodes`" is not specified, then the cache is cleared.  

Note: while the `nodes` function understands the `cacheNodes` option, other functions do not.


### printToPdf(filename, config)

Prints the current screen to the specified PDF file using the browsers print-to-pdf feature. The config argument is a JS object with the following option fields..

| Field name              | Type   | Description |
| ----------------------- | ------ | ----------- |
| landscape               | bool   | Paper orientation. Defaults to false. |
| displayHeaderFooter     | bool   | Display header and footer. Defaults to false. |
| printBackground         | bool   | Print background graphics. Defaults to false. |
| scale                   | float  | Scale of the webpage rendering. Defaults to 1. |
| paperWidth              | float  | Paper width in inches. Defaults to 8.5 inches. |
| paperHeight             | float  | Paper height in inches. Defaults to 11 inches. |
| marginTop               | float  | Top margin in inches. Defaults to 1cm (~0.4 inches). |
| marginBottom            | float  | Bottom margin in inches. Defaults to 1cm (~0.4 inches). |
| marginLeft              | float  | Left margin in inches. Defaults to 1cm (~0.4 inches). |
| marginRight             | float  | Right margin in inches. Defaults to 1cm (~0.4 inches). |
| pageRanges              | string | Paper ranges to print, e.g., '1-5, 8, 11-13'. Defaults to the empty string, which means print all pages. |
| ignoreInvalidPageRanges | string | Whether to silently ignore invalid but successfully parsed page ranges, such as '3-2'. Defaults to false. |
| headerTemplate          | string | HTML template for the print header. Should be valid HTML markup with following classes used to inject printing values into them: - date: formatted print date - title: document title - url: document location - pageNumber: current page number - totalPages: total pages in the document  For example, <span class=title></span> would generate span containing the title. |
| footerTemplate          | string | HTML template for the print footer. Should use the same format as the headerTemplate. |
| preferCSSPageSize       | string | Whether or not to prefer page size as defined by css. Defaults to false, in which case the content will be scaled to fit the paper size. |
| transferMode            | string | return as stream |

Example:

```javascript
p.printToPdf("page.pdf", { landscape: true, scale: 0.8 });
```

### query(selector [, options])

Eqivalent to the GOLang method "[Query](https://pkg.go.dev/github.com/chromedp/chromedp#Query)"

Example:

```javascript
p.query(129, [ "byNodeID", "nodeVisible" ]);

```


### reset(selection [, options])

An element query action that resets the parent form of the first element node matching the selector.

Equilvant to the GOLang [Reset](https://pkg.go.dev/github.com/chromedp/chromedp#Reset) function.


### screenShot(fileName [, selector [, options]] )

Takes a screen-shot of part (or all) of the screen.

If a selector (and, optionally, a list of options) is specified then this function writes a screen-shot of the first of 
the selected elements to the specified file.

If no selector or options are specified then a screen-shot of the visible screen is written to the file.

The `fileName` **must** have an extension of ".png".

Example:

```javascript
p.screenShot("widget.png", widget.nodeId, [ "byNodeID" ]);
```


### scrollIntoView(selection [, options])

An element query action that scrolls the window to the first element node matching the selector.

Equilvant to the GOLang [ScrollIntoView](https://pkg.go.dev/github.com/chromedp/chromedp#ScrollIntoView) function.


### sendKeys(selector, keys [, options])

Equivalent to the GOLang "[SendKeys](https://pkg.go.dev/github.com/chromedp/chromedp#SendKeys)" function.

The `keys` parameter can be..

| Type       | Description                                                    |
|------------|----------------------------------------------------------------|
| any string | The string is sent                                             |
| number 1   | The user name from the credentials specified in `open` is sent |
| number 2   | The password from the credentials specified in `open` is sent  |

Examples:

```javascript
p.sendKeys("#username", "administrator");
p.sendKeys("#username", 1);

```

The special case of numbers 1 or 2 will result in nothing being sent if the `client` argument was not specified in the `open` function.


### setAttributeValue(selector, name, value [, options])

If `value` is null then [RemoveAttribute](https://pkg.go.dev/github.com/chromedp/chromedp#RemoveAttribute) is called, otherwise [SetAttributeValue](https://pkg.go.dev/github.com/chromedp/chromedp#SetAttributeValue)

An element query action that sets the element attribute with name to value (or removes the attribute) for the first element node matching the selector or 


### setCookie(cookieObject)

Sets a cookie with the given cookie data; may overwrite equivalent cookies if they exist.

The cookieObject argument should contain the following fields:
- name
- value
- domain
- path
- duration
- httpOnly
- secure

Equilvant to the GOLang [SetCookie](https://pkg.go.dev/github.com/chromedp/cdproto/network#SetCookie) function.


### setDownloadPath(directoryName)

This is eqivalent to the GOLang code...

```go
browser.SetDownloadBehavior(browser.SetDownloadBehaviorBehaviorAllowAndName).
	WithDownloadPath(directoryName).
	WithEventsEnabled(false)
```


### setJavascriptAttribute(selector, attr, value [, options])

An element query action that sets the Javascript attribute for the first element node matching the selector.

Equilvalent to the GOLang "[SetJavascriptAttribute](https://pkg.go.dev/github.com/chromedp/chromedp#SetJavascriptAttribute)" function.


### sleep(num_seconds)

Equivalent to the GOLang [Sleep](https://pkg.go.dev/github.com/chromedp/chromedp#Sleep) function.

Example:

```javascript
p.sleep(30);

```


### submit(selection [, options])

An element query action that submits the parent form of the first element node matching the selector.

Equilvant to the GOLang [Submit](https://pkg.go.dev/github.com/chromedp/chromedp#Submit) function.


### wait...(selector [, options])

The following GOLang `Wait...` methods are implemented..

| Method Name    | GOLang method                                                                    |
|----------------|----------------------------------------------------------------------------------|
| waitReady      | [WaitReady](https://pkg.go.dev/github.com/chromedp/chromedp#WaitReady)           |
| waitVisible    | [WaitVisible](https://pkg.go.dev/github.com/chromedp/chromedp#WaitVisible)       |
| waitNotVisible | [WaitNotVisible](https://pkg.go.dev/github.com/chromedp/chromedp#WaitNotVisible) |
| waitEnabled    | [WaitEnabled](https://pkg.go.dev/github.com/chromedp/chromedp#WaitEnabled)       |
| waitSelected   | [WaitSelected](https://pkg.go.dev/github.com/chromedp/chromedp#WaitSelected)     |
| waitNotPresent | [WaitNotPresent](https://pkg.go.dev/github.com/chromedp/chromedp#WaitNotPresent) |

Examples:

```javascript
p.waitVisible("#username");
p.waitEnabled(129, [ "byNodeID" ]);

```


### waitQuiet(num_seconds)

This is not a standard chromedp method.

This waits for all the requests to URLs on the navigated-to host to complete (for a maximum of `num_seconds` seconds).

The function returns true if a quiet state was arrived at within the specified number of seconds. Otherwise it 
returns false.

It works by:
- counting the number of http requests made and responses recieved since `navigate` was called.
- matching log messages against the `logPatternSpec` specified to the `navigate` function (if any) and noting the flag associated with the most recent matched message.
- monitoring the CPU usage (clock ticks) of the headless chrome browser (linux only) every second.

The page is deemed to be "quiet" when all the follow conditions remain true for 4 seconds.
- the number of responses received matches the number of requests made.
- the most recently matched log message has an associated flag of `true`.
- the number of CPU clock ticks consumed by the chrome browser process in the last second is zero (linux only).

The behaviour can be modified using environment variables:

| Variable name               | Description                                                                                         |
|-----------------------------|-----------------------------------------------------------------------------------------------------|
| CHROMEDP_IGNORE_CLOCK_TICKS | If `true` then the logic does not check the brower's CPU usage.                                     |
| CHROMEDP_IDLE_COUNT         | The number of seconds for which all the above conditions must match (default is 4).                 |
| CHROMEDP_DUMP_STUCK_PENDING | If not blank, then details of any requests that have not completed in time will be written there.   |
