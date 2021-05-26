# TBUtil {{ .GIT_TAG }} Sub Commands

*Last updated: {{ .STAT.ModTime.Format "2 Jan 2006" }}*

## To do

- custom report handling
- handling of schedules - list / export / import (etc)


## Sub commands

### accept action

**Usage:**

```
tbutil [{cred}] accept action {action_uuid}
```

Accepts the pending action identified by it's uuid. This is equivalent to selecting the action in the UI and clicking "execute".

The action_uuid can be determined using `list actions` or similar commands.

**See also:**
[`list actions`](list-actions),
[`list accepted actions`](list-accepted-actions),
[`print action`](print-action),
[`reject action`](reject-action)

### cluster headroom

See: [`print cluster headroom`](print-cluster-headroom)

































































































### crypt

The "crypt" command is used to add encrypted passwords to user and target export files. It has six modes of operation..

```
tbutil crypt
```

This is the tool's interactive mode. It presents the following menu...

```
c: create key file
d: delete key file
t: add password to 'target' json file
u: add password to 'user' json file
q: quit
```

These actions are the same as those listed below for the CLI syntaxes, except that the file names are requested interactively rather than being specified on te command line.

```
tbutil crypt -create-key
```

The `-create-key` option is used to create the random encryption key file used by `-target`, `-user` and `-encode`. The key must exist before those commands can be used. The key is stored in the file $HOME/.tbutilkey.

Note 1: If this file is deleted or changed then tbutil will no longer be able to import the users and targets who's passwords have been stored in the export files.

Note 2: If you wish to copy the import files over to another system and import them by running "tbutil import ..." there, you should also copy the .tbutilkey file over.

Note 3: This command is normally run by the tbutil `install` program so you will not normally need to run it yourself.

```
tbutil crypt -delete-key
```

The `-delete-key` option can be used to delete the key file created with `-create-key`.

Note: This will effectively invalidate any user or target export files who's passwords have been written using the now-deleted key.

```
tbutil crypt -proxy {http_proxy_file}
```

The `-proxy` option adds the encrypted password to a proxy export file created with [`export http proxy config`](export-http-proxy-config) so that it can be used with [`import http proxy config`](import-http-proxy-config).

Note: The command is interactive and asks for the password from the user but hides what is typed. It also accepts the password from an "input redirect" file, in which case the prompts are not displayed.

```
tbutil crypt -target {target_file}
```

The `-target` option adds the encrypted fields (passwords etc) to a target export file created with [`export target`](export-target). Note that this **must** be done before the file can used by [`import target`](import-target).

Note: The command is interactive and asks for the passwords etc from the user but hides what is typed. It also accepts the answers to its questions from an "input redirect" file, in which case the prompts are not displayed.

```
tbutil crypt -user {user_file}
```

The `-user` option adds the encrypted password to a user export file created with [`export user`](export-user). Note that this **must** be done before the file can used by [`import user`](import-user).

Note: The command is interactive and asks for the password from the user but hides what is typed. It also accepts the password from an "input redirect" file, in which case the prompts are not displayed.

```
tbutil crypt -encode {clear_text}]
```

The `-encode` option prints the encoded version of the supplied clear-text password. This is useful for scripts that create import files and need to patch the passwords directly.

**See also:**
[`export target`](export-target),
[`import target`](import-target),
[`import targets`](import-targets),
[`export user`](export-user),
[`import user`](import-user),
[`import users`](import-users),

































































































### delete policy

**Usage:**

```
tbutil [{cred}] delete automation policy [-d] [-by-name] {policy_id_or_name} ...
tbutil [{cred}] delete all placement policies [-v]
tbutil [{cred}] delete placement policy [-by-name] {policy_id_or_name} ...
```

Delete the specified placement or automation policy by ID or name (if the `-by-name` option is used).

If you specify `-d` then any associated schedule will also be deleted if no other policies refer to it.

The `all` variant deletes all the existing placement policies. Option `-v` makes this verbose. See `reset policy` for the command to do something similar for autmation policies.

**See also:**
[`export all policies`](export-all-policies),
[`export policy`](export-policy),
[`import policy`](import-policy),
[`list policies`](list-policies),
[`print policy changes`](print-policy-changes),
[`reset policy`](reset-policy)

### delete report instance

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] delete report instance {id_or_filename} ...
```

Deletes the specified report instances from the Turbonomic file system. Use the [`list report instances`](list-report-instances) command to get the IDs of the reports to delete.

**See also:**
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)

### delete report schedule

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] delete report schedule {id} ...
```

Deletes the specified report schedules from Turbonomic. Use the [`list report schedules`](list-report-schedules) command to get the IDs of the schedules to delete.

**See also:**
[`delete report instance`](delete-report-instance),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)




















### delete schedule

```
tbutil [{cred}] delete all schedules [-v]
```






























































### downgrade credentials

**Usage:**

```
tbutil downgrade credentials
```

Reverses the effect of [`upgrade credentials`](upgrade-credentials) and returns the `.tbutilrc` file into the format understood by `tbutil` version 1.1r and earlier.

**See also:**
[`save credentials`](save-credentials),
[`upgrade credentials`](upgrade-credentials)

### download report instance

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] download report instance {id} {target_file_name}
```

Downloads an existing report instance file. You can find the ID and file name from the output of the [`list report instances`](list-report-instances) command.

**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)

### execute report query

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] execute report query [-j|-s ..|-y|-x ..] [-columns ..] [-o {csv_file}] {template_id_or_filename} {query_name} [{parameter} ...]
```

This allows you to run a query that is embedded in a report template stored on the Turbonomic instance.

You need to identity the query by is template name and query id. You can find the template names using [`list report templates`](list-report-templates), and query names for a selected template using [`list report queries`](list-report-queries) (which also indicates the number of parameters to be passed to the query).

The command supports the following set of [common format_options](common-options): `-j`, `-s`, `-y`, `-x` and `-columns`.

For queries that return large amounts of rows, this command can consume a lot of memory. In such cases you can use the `-o` option to cause the MySQL plugin to write the ouput directly to the named CSV rather than holding it in memory.

If [`list report queries`](list-report-queries) shows that the query takes parameters, then the values specified on the command line will be passed to the query.

**Example:**

"`tbutil list report templates -l`" lists existing report template details, of which we select one entry for use ..

```
File Name                                    Category                 Title                                                 
-------------------------------------------  -----------------------  --------------------------------------------
...
vm_group_daily_over_under_prov_grid_30_days  Capacity Management/VMs  Month Based VM Group Over Under Provisioning
...
```

"`tbutil list report queries -l vm_group_daily_over_under_prov_grid_30_days`" gives the following output, showing a potentially interesting query called `underprovisioned_vms` which takes one parameter. From here we can also get a clue that the parameter should be the UUID of a VM group.

```
Query Name                  N. Params  SQL Size  Param Names               
--------------------------  ---------  --------  --------------------------
overprovisioned_vms                 2      2294  n_days, selected_item_uuid
underprovisioned_vms                1      2363  selected_item_uuid        
dormant_vms_count                   1      1487  selected_item_uuid        
customer_image                      1        79  customer_name             
underprovisioned_vms_count          1      2379  selected_item_uuid        
vm_groups                           1       583  selected_item_uuid        
thresholds                          0       552                            
active_over_vms_count               2      2331  n_days, selected_item_uuid
```

We need the UUID of a group in order to run the `underprovisioned_vms` query, and can use [`list groups`](list-groups) to find it. Once found, we can run the query like this..

```
tbutil execute report query vm_group_daily_over_under_prov_grid_30_days underprovisioned_vms b70b26eb25501faac470c
```

This gives an output like this (this has been contracted to fit here)...

```
instance_name                            thin_provisioned  thin_used  avg_cpu  max_cpu  avg_mem  max_mem ...
---------------------------------------  ----------------  ---------  -------  -------  -------  ------- ...
pankaj.batra - Clone of BarryDEMO        0                 0          0.868    1.666    0.693    0.92    ...
EndreDemo                                0                 0          0.924    1.526    0.367    0.77    ...
VDI-MikeI ZVM                            0                 0          0.971    1.362    0.103    0.49    ...
V0050569C57DD (rds.demo.turbonomic.com)  0                 0          0.989    1.245    0.164    0.99    ...
tess.turbonomic-opsmgr-6.2.11.ova        0                 0          0.877    1.094    0.853    0.96    ...
```


**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)




































































### export all policies

**Usage:**

```
 tbutil [{cred}] export [all] automation policies [-v] {directory_name}
 tbutil [{cred}] export [all] placement policies [-v] {directory_name}
```

These commands create the specified directory (which must not already exist) and record the exported details of the policies in files in there. The directory is suitable for importing using the [`import all policies`](import-all-policies) commands.

The `-v` option causes the export files to contain the full, unmodified DTO structures for the policies. These files are NOT suitable for re-importing.

**See also:**
[`delete policy`](delete-policy),
[`export policy`](export-policy),
[`import policy`](import-policy),
[`list policies`](list-policies),
[`print policy changes`](print-policy-changes),
[`reset policy`](reset-policy)

### export policy

**Usage:**

```
 tbutil [{cred}] export automation policy [-j|-s ..|-y] [-by-name] [-src ..] [-defaults] {policy_uuid_or_name}
 tbutil [{cred}] export placement policy [-j|-s ..|-y] [-by-name] [-src ..] {policy_id_or_name}
```

Exports the specified placement or automation policy by printing a JSON document that can be used to re-import the same policy using [`import policy`](import-policy). The policy can be specified by name or ID, which can be discovered using [`list policies`](list-policies).

If any of the allowed [common formatting options](common-options) are specified, then the output is the unprocessed output of the API call used. The resulting text is NOT suitable to be imported using [`import policy`](import-policy).

The supported formatting flags are `-j`, `-s` and `-y` (see [common formatting options](common-options))

The `-src` option can be used to read policy data in from the specified json file (which has been created using the [`list policies`](list-policies) command with the `-j` option).

The `-defaults` option causes the exported data to contain the default values for the policy rather than the actual ones.

**See also:**
[`delete policy`](delete-policy),
[`export all policies`](export-all-policies),
[`import policy`](import-policy),
[`list policies`](list-policies),
[`print policy changes`](print-policy-changes),
[`reset policy`](reset-policy)

### export report

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] export report query {template_id_or_filename} {name}
```

```
tbutil [{cred}] export report template {template_id_or_filename}
```

These commands can be used to export a representation of a report template or the SQL queries it contains. This can be useful to explore how the reports gather and present the metrics they include.

The `export report query` command returns a SQL query script.

The `export report template` command returns the report template, converted into a JSON document. Note that this cannot be used to edit and re-import the report, but assists in gaining an understand of how the report works.

Use [`list report templates`](list-report-templates) to see the known templates and [`list report queries`](list-report-queries) to list the SQL queries used by a report.

You can also use [`execute report query`](execute-report-query) to actually execute a SQL query contained within a report template definition.

**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)























































































































































































































































### import group

**Usage:**

```
tbutil [{cred}] import dynamic group [-create|-edit] [-dry-run] {file_name}
tbutil [{cred}] import static group [-j [-create|-edit] [-ignore-case] {file_name}
tbutil [{cred}] import my groups [-clean] {directory_name}
```

The singular variants of this command import a group using the definition generated by the matching [`export group`](export-group) command.

The name of the file is specified in the `file_name` argument.

The command line options are common to many `import` commands. See [common options](common-options) for details.

The usual process for exporting a re-importing a group is as follows..

- Find the UUID of the group of interest in the Turbonomic instance in which it already exists.
    - Eg: `tbutil @instance1 ` [`list groups`](list-groups) ` -l`
- Export the group, and save the details in a JSON format file
    - Eg: `tbutil @instance1 ` [`export static group`](export-group) ` 0NQoJNqEemds5DLjBIQ1w > group1.json`
- Edit the file to make other changes if needed
    - Eg: `vi group1.json`
- Import into the target Turbonomic instance
    - Eg: `tbutil @instance2 ` [`import static group`](import-group) ` -create group1.json`

The plural variant imports custom (aka `my`) groups from the files contained in the specified directory. The directory should have been created and populated using the [`export my groups`](export-group) command. The `-clean` flag causes the tool to delete all custom groups that are not mentioned in any of the files in the directory (though system-generated groups are left in place).

**See also:**
[`create static group`](create-static-group),
[`delete group`](delete-group),
[`export group`](export-group),
[`list groups`](list-groups),
[`list group members`](list-group-members),
[`list related groups`](list-related-groups)


























### import policy

**Usage:**

```
tbutil [{cred}] import automation policies [-clean] {directory_name}
tbutil [{cred}] import automation policy [-j] [-create|-edit] [-reset-defaults] {file_name}
tbutil [{cred}] import placement policies [-clean] {directory_name}
tbutil [{cred}] import placement policy [-j] [-create|-edit] {file_name}
```

The plural vesions of these commands import all the policies of the specified type from the name directory. The directory in question should have been created using `export all ... policies` against a Turbonomic instance running the same release of software (or at least: where the policy DTO is the same).

The `-clean` flag causes all policies not listed in the directory to be deleted or (in the case of default automation policies) to be reset to the default values.

The single versions of the commands import a single policy. `-create` or `-edit` can be used to mandate that the policy does not pre-exist (`-create`) or does (`-edit`).

The `-reset-defaults` flag resets ALL fields in the policy to their default values before applying the subset of values specified in the import file.


**See also:**
[`delete policy`](delete-policy),
[`export all policies`](export-all-policies),
[`export policy`](export-policy),
[`list policies`](list-policies),
[`print policy changes`](print-policy-changes),
[`reset policy`](reset-policy)













































































































































### license

































































































































































### list hosts

See: [`list pms`](list-pms)












































### list policies

**Usage:**

```
tbutil [{cred}] list [all] placement policies [-l|-j|-s ..|-y|-x ..] [-src ..] [-columns ..] [-jsfilter ..]
tbutil [{cred}] list [all] [default|scoped] automation policies [-l|-j|-s ..|-y|-x ..] [-src ..] [-columns ..] [-jsfilter ..]
```

**See also:**
[`delete policy`](delete-policy),
[`export all policies`](export-all-policies),
[`export policy`](export-policy),
[`import policy`](import-policy),
[`print policy changes`](print-policy-changes),
[`reset policy`](reset-policy)

### list policy changes

```
tbutil [{cred}] list automation policy changes [-src ..] {policy_uuid_or_name}
```






















































### list report instances

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] list report instances [-l|-j|-s ..|-y|-x ..] [-columns ..]
```

**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)

### list report queries

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] list [all] report queries [-j|-s ..|-y|-x ..] [-columns ..] {template_id_or_filename}
```

**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report schedules`](list-report-schedules),
[`list report templates`](list-report-templates)

### list report schedules

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] list report schedules [-l|-j|-s ..|-y|-x ..] [-columns ..]
```

**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report templates`](list-report-templates)

### list report templates

Note: only support on Turbonomic version 6.

**Usage:**

```
tbutil [{cred}] list report templates [-l|-j|-s ..|-y|-x ..] [-columns ..]
```

**See also:**
[`delete report instance`](delete-report-instance),
[`delete report schedule`](delete-report-schedule),
[`download report instance`](download-report-instance),
[`execute report query`](execute-report-query),
[`export report`](export-report),
[`list report instances`](list-report-instances),
[`list report queries`](list-report-queries),
[`list report schedules`](list-report-schedules)

































































































































































### opensource licenses

```
tbutil opensource licenses
```


















































### print headroom stats













































































### rediscover target

**Usage:**

```
tbutil [{cred}] rediscover target [-by-name] {target_id_or_name} ...
```

**See also:**
[`crypt`](crypt),
[`delete target`](delete-target),
[`export target`](export-target),
[`import target`](import-target),
[`import targets`](import-targets),
[`list targets`](list-targets),
[`validate target`](validate-target)

### reject action

**See also:**
[`accept action`](accept-action),
[`list actions`](list-actions),
[`list accepted actions`](list-accepted-actions),
[`print action`](print-action)

### reset policy

**Usage:**

```
tbutil [{cred}] reset all automation policies [-v] [-d]
tbutil [{cred}] reset automation policy [-by-name] {policy_uuid_or_name}
```

Resets the identified policy to it's default configuration. The policy ID or name can be determined using [`list automation policies`](list-policies).

If the option `-by-name` is used, then the policy name (rather than it's ID) should be used as the argument.

The `all` variant resets all the existing default automation policies and deletes an existing custom automation policies. The `-v` option instructs the tool to be verbose. The `-d` option means that releated schedules will be deleted too.

**See also:**
[`delete policy`](delete-policy),
[`export all policies`](export-all-policies),
[`export policy`](export-policy),
[`import policy`](import-policy),
[`list policies`](list-policies),
[`print policy changes`](print-policy-changes)







### save credentials

The 'save credentials' commands request the credential information from the user interactively and save it (by default) in the file '$HOME/.tbutilrc' against the credential_key specified on the command line (or '@default' if none was specified).

This file will then be used as the source of credentials when the utility is run without credentials being specified on the command line or environment, or when a credential_key (preceded by "@") is specified.

The name of the file used can be changed by setting the environment variable `TURBO_CREDENTIALS_FILE`.

Only limited validation of the answers is performed, so errors made when entering the fields will be detected only when they are used to establish a connection.

```
tbutil [@cred] save credentials [-help] [-advanced]
```

This command saves the credentials needed to access the Turbonomic REST API.

It asks for the following fields:

- Protocol (must be 'http' or 'https')                  - *advanced mode only*
- Host name or IP address
- Port number (blank to use the default protocol port)  - *advanced mode only*
- URI path (blank to use the default '/vmturbo/rest')   - *advanced mode only*
- API/UI User name and Password

The password is entered with echo turned off, and it is stored in the file using AES encryption.

```
tbutil [@cred] save ssh credentials [-help] [-advanced]
```

The "save ssh credentials" command saves credentials for accessing the ssh service on the Turbonomic instance. This is used for accessing the MySQL DB (or other features) on the instance platform using tunnels.

The command asks the following questions..

- SSH user login name
- SSH authentication type (1:password, 2:certificate, 3:agent)
- SSH login password (for auth type 1 only)
- SSH private key file (for auth type 2 only)
- SSH port (default is 22. Can include a host name if different from the API host) *advanced mode only*

```
tbutil [@cred] save db credentials [-help] [-advanced]
```

This command saves the credentials needed when accessing the MySQL database on the Turbonomic instance. A number of different connection styles are supported.

The command asks the following questions and presents some information to help you select the best answers.

- MySQL DB name
- MySQL DB LoginName (default='vmtreader')
- MySQL DB password
- MySQL Connection type
    - 1=direct/local
    - 2=direct/remote
    - 3=ssh tunnel for Classic
    - 4=ssh tunnel for XL
- MySQL Service Port (default=3360)

```
tbutil [@cred] save all credentials [-help] [-advanced]
```

This command runs all three commands listed above as a single command.

#### Non-interactive use

You can specify the answers to any of the questions asked by these commands by using
the following environment variables...

| Variable | Description |
| -------- | ----------- |
| TURBO_CRED_PROTOCOL    | (Advanced mode only) The REST API protocol (http or http). |
| TURBO_CRED_HOST        | The host name or IP of the Turbonomic instance. |
| TURBO_CRED_PORT        | (Advanced mode only) The port at which the REST API can be reached. |
| TURBO_CRED_PATH        | (Advanced mode only) The URI base path. By default this is "/vmturbo/rest". |
| TURBO_CRED_USER        | The user name used to access the REST API. "administrator"is the standard admin user. |
| TURBO_CRED_PASS        | The REST API password. |
| TURBO_CRED_SSH_USER    | The SSH user name . |
| TURBO_CRED_SSH_AUTH_TYPE | The type of SSH authentication.<br>1: direct/local<br>2: direct/remote<br>3: ssh tunnel<br>4: ssh tunnel for XL |
| TURBO_CRED_SSH_PASS    | SSH Password (for auth type 1). |
| TURBO_CRED_SSH_PORT    | (Advanced mode only) SSH service port to connect to. |
| TURBO_CRED_SSH_KEYFILE | Path name of the SSH key file (for auth type 2). |
| TURBO_CRED_DB_NAME     | Name of the MySQL database. |
| TURBO_CRED_DB_USER     | The MySQL DB user name (recommended: vmtreader). |
| TURBO_CRED_DB_PASS     | The MySQL DB password for the specified user. |
| TURBO_CRED_DB_CONNTYPE | A code that indicates the style of MySQL connection to use.<br>1: local<br>2: direct/remote<br>3: ssh-tunnel<br>4: tunnel for XL |
| TURBO_CRED_DB_PORT     | The MySQL service port number. |

**See also:**
[`downgrade credentials`](downgrade-credentials),
[`upgrade credentials`](upgrade-credentials)

### script

```
tbutil [{cred}] -s|script {js-file-name} [{arguments} ...]
```



















### stats

This is an alias for [`print stats`](print-stats)


### upgrade credentials

**Usage:**

```
tbutil upgrade credentials
```

Changes the way passwords are stored in the .tbutilrc file to give better security than provided by 1.0 and 1.1 versions of the tool. Once updated, the file cannot be copied and used on other platforms even if their host names are the same (which was a short-coming of the earlier method).

Note that once upgraded, the passords cannot be used by the earlier tbutil releases that relied on the older approach (1.0 and 1.1). If you need to use an earlier version then you can reverse the upgrading by running the [`downgrade credentials`](downgrade-credentials) sub command.

**See also:**
[`save credentials`](save-credentials),
[`downgrade credentials`](downgrade-credentials)

### validate target

**Usage:**

```
tbutil [{cred}] validate target [-by-name] {target_id_or_name} ...
```

**See also:**
[`crypt`](crypt),
[`delete target`](delete-target),
[`export target`](export-target),
[`import target`](import-target),
[`import targets`](import-targets),
[`list targets`](list-targets),
[`rediscover target`](rediscover-target)

### version

This is an alias for [`print version`](print-version)

### wasted storage

This is an alias for [`list wasted storage`](list-wasted-storage)





