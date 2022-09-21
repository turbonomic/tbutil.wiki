NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# API Error handling

Errors returned by Turbonomic in response to API requests made by the tool result in exceptions being thrown by the `client` API functions. You can catch these using JavaScript's try/catch syntax. You can also obtain details of the error body (if it was in a JSON format) using `client.lastException()`. This typically returns an object with two or three fields (type [integer], exception [string] and optionally: message [string]).

```
try {
  var opts = {
    q: "",
    types: args[0]
  }
  var rtn = client.getSearchResults(opts)
} catch (err) {
  eprintln("ERROR : "+err);
  eprintln(client.lastException().message)
}
```
