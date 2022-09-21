NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# lint

**Usage:**

```
tbutil [{cred}] lint [-l|-x ..]
```

Checks for (and lists) the following issues in the configuration of the Turbonomic instance.

- Automation policies that:
  - Are scoped to a non-existent group.
  - Refer to one or more missing cloud computing tiers.
  - Refer to one or more missing workflows (web hooks or action scripts).
- Dynamic groups that:
  - Have one or more filters that refer to non-existent entities.
- Placement policies that:
  - Are scoped to a non-existent group.
- Users that:
  - Are scoped to a non-existent group.

The following [[common formatting options|common-options]] are supported: `-l`, `-x`.
