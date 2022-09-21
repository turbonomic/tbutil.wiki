NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# delete market

**Usage:**

```
tbutil [{cred}] delete market [-wait] {market_id} ...
```

Deletes the specified market (created as the result of running a plan). Note: this should be a **plan** market, not the live running market.

You can find the market's ID from the output of "[[list markets|list-markets]]".

If the market is associated with a plan, then the related scenario objects will also be deleted.

Market deletion normally runs in the background, but you can use the `-wait` flag to wait until the job is complete.

**See also:**
"[[list markets|list-markets]]",
"[[print market|print-market]]"
