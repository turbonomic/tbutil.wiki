NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# accept action, reject action

**Usage:**

```
tbutil [{cred}] accept action {action_uuid}
tbutil [{cred}] reject action {action_uuid}
```

Accepts (or rejects) the pending action identified by it's uuid.

"Accept" is equivalent to selecting the action in the UI and clicking "execute".

The action_uuid can be determined using `list actions` or similar commands.

**See also:**
"[[list actions|list-actions]]",
"[[list accepted actions|list-accepted-actions]]",
"[[print action|print-action]]"

