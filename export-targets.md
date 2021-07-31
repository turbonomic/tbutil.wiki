# export targets

**Usage:**

```
tbutil [{cred}] export [cloud|onprem] targets [-v] [-ask-secrets|-random-secret|-get-secrets ..] {directory_name}
```

Exports details of all (or "cloud" or "onprem") targets to the named directory in a format that is suitable for re-importing.

The following types of target are excluded..
- Derived targets
- Kubernetes (kubeturbo) targets.
- Action Script targets.

Note:
- This command cannot be used against IWO.

Option "-v" causes the command to write the full target details (as returned by the API) to the files - but this is **not** suitable for re-importing.

Option "-random-secret" causes random, encrypted values to be used for all target secret fields (such as passwords). This allows the targets to be re-imported although they will fail validation. The administrator can then use the UI to supply the correct values. An alternative to this approach is to use the [[`crypt`|crypt]] sub command to add the real passwords (encrypted) to the files before importing.

Option `-get-secrets` is used to identify a script containing a JS function that returns a JS object map of the clear-text secrets for the target who's DTO is provided as an argument. This can be used to integrate with external storage to determine the secrets. The function takes two arguments: the REST API client handle and the target DTO. Here's a very trivial example (note the syntax for decalaring it)..

```javascript
return function(c, t) {
	if (u.type == "vCenter") {
	    return { password: "I bet you'd never guess" };
	}
	return null;
};
```

**See also:**
[[`crypt`|crypt]],
[[`delete target`|delete-target]],
[[`export targets`|import-targets]],
[[`import target`|import-target]],
[[`list targets`|list-targets]],
[[`rediscover target`|rediscover-target]],
[[`validate target`|validate-target]]
