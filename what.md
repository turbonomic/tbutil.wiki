NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# what

```
tbutil [{cred}] what {method} {url-fragment}
```

Given a REST method and url fragment, this command displays details about the TbScript client method that implements the method. For example, the command:

```shell
tbutil what post /search

```

Returns (for a 8.2.3 Turbonomic instance)..

```text
Get members based on filter

  client.getMembersBasedOnCriteria( _opts, _body:GroupApiDTO )

  Returns: array of BaseApiDTO

  Valid options:
    ascending           : boolean
    aspect_names        : array of string
    cursor              : string
    limit               : integer
    order_by            : string (COST, NAME, SEVERITY, UTILIZATION)
    q                   : string
    query_type          : string (CONTAINS, EXACT, REGEX)

  See: https://github.com/turbonomic/tbutil/blob/v2.0f/docs/API/8.2.0.md#getmembersbasedoncriteria

1 matches found

```
