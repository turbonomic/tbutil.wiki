# TBUtil Hot/Warm Standby Pod

| Label          | Value       |
| -------------- | ----------- |
| Date           | 25 juil. 2023 |
| Author         | Chris Lowth - christopher.lowth@ibm.com |
| TBUtil version | 3.2 |


## Important notes

**#1: Use cases.**

_This tool copies configuration data from an active "HOT" Turbonomic V8 (CWOM 3) system to a standby "WARM" one that runs the EXACT SAME VERSION of software._

_If, however you need a way to migrate configuration from one Turbonomic V8 instance to another of an earlier release, then you should first upgrade the older instance to match the newer, then (and only then) you can use the tool described here in "single shot" mode to perform the migration (see the "Single-Shot mode" section, below)._

_If you are looking for an approach to migrating from Turbonomic V6 to V8 (or CWOM 2 to 3), then "[TbMigrate](https://github.com/turbonomic/tbmigrate)" is what you need, not this tool._

**#2: Restarting the mechanism after a software update.**

_If your tbutil-hotwarm pods are terminated following a software update, refer to the section "Restarting the mechanism after updating the Turbonomic release" at the end of this document._


## Introduction

The tool copies the following configuration elements from an active ("hot") instance to a running standby ("warm" or "mirror") instance.

- Targets (but see notes about passwords etc).
- Custom groups.
- Custom placement and automation policies.
- Schedules.
- Custom templates.
- Dashboards and user home page changes (see notes below).
- SMTP configuration.
- HTTP Proxy configuration.
- Persistence configuration.
- AD server configuration.
- AD users and groups.
- Local users (but see notes about passwords).

It does not copy:

- Historic metrics.
- Action history.
- Action Script targets.
- Plans.
- Reservations.
- Billing and cost configuration.
- Licenses.
- Feedback, diagnostic or logging levels.
- Custom report definitions.
- Custom K8S pods (eg: action scripts).

Since the two instances target the same infrastructure, all actions are disabled in the warm and should only be turned on in the event of a failure of the hot instance.

## Dependencies and notes

The following points should be noted prior to deploying the hot/warm logic.

- The tool works with Turbonomic version 8 and CWOM 3 only.
  - It can not be used with IWO or earlier versions of CWOM or Turbonomic.
- Both the hot and warm instances must be up and have a valid license.
  - The licensed features on the two instances must be the same.
- The hot and warm instances should be running identical versions of Turbonomic. If you update the hot instance, you should also update the warm to the same release. The mirroring will not work if there is a mismatch.
- The two instances should be configured with the same set of feature pods enabled in their respective "yaml" files. And, ideally, all other parameters (apart from IP addresses and SSL certificates etc) should match.
- If you choose to configure the targets on the warm by hand (see the notes below), then they must be configured to match their counterparts in the hot EXACTLY. This means:
  - The spelling and letter case used for the host name and all other parameters must match.
  - The same user accounts must be used.
  - All "hot" instance targets must be present in the "warm" instance.
  - "warm" must not have any targets that are not also present in "hot".
  - All targets on both instances should be fully validated.
- The tbutil-hotwarm pod should be deployed and used on the **warm** instance following the steps below. If mirroring of dashboards and user home page changes is required, then a slave copy of the pod on the hot is also required.
- Network routing and firewalls should allow the tbutil-hotwarm pod on the warm instance to access the following TCP/IP ports on the hot instance:
  * port 443 (the Turbonomic REST API port).
  * port 31322 (for a trusted SSH connection, but only if you require mirroring of dashboards).
- The name and password for an administrator needs to be known for both instances. If the password is changed in either instance then the change must also be made to the configuration of the hot/warm logic by re-running the "hot-warm-setup" command.
- The "hot-warm.log" file (in /home/tbutil on the warm instance) should be reviewed from time to time to verify that the logic is not experiencing any issues.
- Schedules that end in the past cannot be migrated, and neither can policies that use them. You should consider deleting or updating these policies or schedules.
- Group and other object name duplication can cause problems. Review the hot-warm.log file for details.
- Policies or dashboards that are scoped to objects that have been deleted in the "hot" cannot be fully migrated. You should fix these in the hot instance.
- If the HTTP proxy uses a password, the migration of that element will not currently work.


***Dashboards***

In order to copy dashboards created by users other than the administrator, the tool needs access to the MySQL database on both the hot and warm systems.

In this case you will run the tool, as usual, on the warm system, and it will use an "ssh" connection to the hot to collect the information needed. To allow this to happen, we need to install the tool on both instances and set up a one-way SSH trust between them. The process involved in setting this up is handled for you by the `hot-warm-setup` script.

Although the tool is installed on both instances in this case, you will still drive the configuration and operation of the pod from the warm instance alone. The hot instance pod acts as the warm's slave in this context.

If you dont need to copy dashboards (other than those created by the administrator) then the hot/warm pod need only be installed on the warm instance.


***Target secrets***

The majority of targets have at least one "secret" configuration value (such as a password or token). For very good reasons of security, Turbonomic's API doesn't provide a facility for exporting them.

This means that mirroring targets needs to involve:
* Either - using random (or user-specified) known-to-be-wrong secrets (for new targets) which the administrator subsequently corrects using the UI. This is the approach taken by the default configuration. When this option is used, secrets on any existing targets in the warm are not changed.
* Or - configuring the targets in the warm instance by hand using the UI before running the tool.
* Or - providing a JSON file that contains the needed secret values (optionally: encrypted).
* Or - providing some custom code and data to extract the secrets from an accessible source (this involves writing some script code).

So: you either need human intervention to supply the right secret strings OR you need a JSON file or custom script to do the work (Turbonomic field staff can assist you with these options).


***Target dependencies***

It is important to understand that the discovery of targets can often be a pre-requisite for the correct population of groups, policies, dashboards, users and user groups that depend on the entities that they discover.

And further: target discovery takes time.

For these reasons, it is likely that the tool will report group or scope errors when it is first run and following the discovery of new targets on the warm instance. These errors will show up in the tool's log file. The good news is that these issues are likely to resolve when the tool is next run following a time delay, typically during the following day's run.

Some targets use group scopes in their configuration. These targets may also fail to validate if the group on which they depend has not been properly discovered or cloned. So there may be a chain of dependencies at play:
* Scoped targets depend on groups
* But those groups may also depend on un-scoped targets.

This can mean that it actually takes three runs of the tool following the creation of new targets in the hot instance to reach stability and provide a full copy. However the good news is: the risk involed is mitigated by the fact that all the required entity definitions are held in the export files stored in a persistent volume in the warm instance's file system, which means that even if the hot instance fails before the warm instance has a full mirror, the situation can quickly be remedied by re-running the "import" phase of the tool.


***Local users***

The Turbonomic API does not expose local user passwords (quite rightly so). This means that the tool cannot copy passwords when copying local users. Two approaches to this problem are supported. You can:
* Either specify that **new** local users are allocated random passwords (or a fixed one), which the administrator must subsequently change using the warm system's UI.
* Or: supply JS code that returns the password to use for new users.

Note #1 - passwords for existing local users are never changed by the tool.

Note #2 - the "administrator" user is never touched by the import process.


## Installation

The hot/warm tool is installed as a K8S pod in the Turbonomic name space in the warm instance.

If your requirements include the mirroring of dashboards created by users other than the administrator, then a second copy of the pod needs to be installed on the hot instance as well, but nearly all the configuration and control will still be done from the warm.


### Step 1: Install the pod(s)

Install the container as a K8S pod onto the warm instance by following [these instructions](K8S-INSTALL) using the word "hotwarm" as the pod flavour.

In all the `kubectl` commands shown below, replace "{NAMESPACE}" with either "turbonomic" or "tbutil", depending on where you installed the pod.

If your requirements include the mirroring of dashboards, then:
* install the pod on the hot system as well, following the same instructions as above for the warm.
* to avoid confusion: make sure you give the same answers to the "yamlmaker" questions that you used for the warm instance.
* once the pod has been installed on the hot, give its "tbutil" user a temporary password..
  * `kubectl -n {NAMESPACE} get pods`  (note the tbutil-hotwarm pod's full name)
  * `kubectl -n {NAMESPACE} exec -ti {TBUTIL-HOTWARM-POD-FULL-NAME-HERE} -- sudo passwd tbutil`
  * note: you should NOT do this on the warm instance.
  * also note: this temporary password will be deleted for you automatically during the configuration process.


### Step 2: Configure the mechanism's options.

The mechanism can be configured by editting the `hotwarm.json` file to fine tune its actions. In most cases, the supplied file contains suitable default values that you wont need to change.

If you need to edit the file, copy it from `/usr/local/config/hotwarm.json` to `/home/tbutil/hotwarm.json` on the warm instance and edit the copy. If you dont do it this way, your changes will be lost if the pod is ever stopped and recreated.

Note: do not edit the file on the hot instance.

The configuration file is JSON formatted and contains a block of parameters per entity type that can be mirrored. These are..
* active_directory
* automation_policies
* dashboards
* groups
* http_proxy
* local_users
* placement_policies
* retention
* schedules
* smtp
* targets
* templates
* topology_definitions

Each block has an `enabled` parameter that indicates whether entities of that object type should be mirrored or not. A value of `true` causes the type to be included. `false` causes it to be skipped.

Some blocks (but not all) have a boolean `clean` parameter. This indicates whether candidate objects of that type that exist in the warm but do not exist in the hot should be removed from the warm. It can be `true` (to perform the cleanup) or `false` (to leave redundant objects in place). By default (unless you change the configuration) this flag is set to `true` for all the relevant entity types.

Note: the "targets" block does not support the "clean" flag. Excess targets must be deleted (if desired) by hand using the Warm instance UI.

In addition to these common settings, the following advanced options are available:

| Section          | Setting name       | Description                                                                                           |
| ---------------- | ------------------ |-------------------------------------------------------------------------------------------------------|
| active_directory | groups             | Sub-block containing "enabled" and "clean" options for AD groups.                                     |
| active_directory | users              | Sub-block containing "enabled" and "clean" options for AD users.                                      |
| dashboards       | include_home_pages | Boolean: whether or not to include user's individual customised home pages when migrating dashboards. |
| local_users      | fixed_password     | Optional fixed password to use for any new local users.                                               |
| local_users      | get_passwords      | Optional name of file containing JS code to return passwords to use for new local users (see note#1)  |
| local_users      | random_passwords   | Boolean: should new local users be assigned random passwords?                                         |
| targets          | get_secrets        | Optional name of file containing JS code that returns secrets for targets (see note#1 and note#3)     |
| targets          | secrets_file       | Optional name of a JSON file that contains the secrets for your targets (see note#1, and note#2).     |
| targets          | random_secrets     | Boolean: should secret fields of new targets be assigned random values?                               |

*Note #1: If you are cloning dashboards created by users other than the administrator (and hence have a copy of the pod installed on the hot instance) then the JS code file and any files it refers to need to be stored on the file system of the hot instance - ideally in the persistent volume. If you are not cloning non-administrator dashboards then these files should live on the warm instance.*

*Note #2: The format of the required file is described in [here](_target-secrets-file)*

*Note #3: See the documentation for the `-get-secrets` option of the `export targets` command [here](export-target).*

The configuration file also contains a section called "unsafe" that includes options that should NOT normally be set to true. In some rare cases you may consider turning them on, however we suggest that you seek advise from Turbonomic's professional services team first.

### Step 3: Configure credentials and CRON job

This step is not required if you are updating from the earlier release because the configuration is stored in the persistent volume (unless you have deleted the PV, of course).

Execute an interactive BASH shell in the pod on the warm instance..

```shell
kubectl -n {NAMESPACE} exec -it {TBUTIL-HOTWARM-POD-FULL-NAME-HERE} -- /bin/bash
```

From inside the pod, run the command "hot-warm-setup" to set up the credentials for local (warm) and remote (hot) instances and define the time when the script should run.

```shell
hot-warm-setup
```

Answer the questions asked.

If you wish to review the cronjob defined by this process, just run the command `crontab -l` in the warm instance's pod.

Refer to "Running the full sync in real time" below for instructions on the running the sync to test your configuration.

Once completed, exit the pod shell session by typing the command `exit`.


## Uninstalling

If you wish to uninstall the hot/warm mechanism then follow the instructions under the "Uninstalling" section of [these instructions](K8S-INSTALL) using the word "hotwarm" as the pod flavour.

Note: if you have installed the pod on the hot instance as well as the warm (to satisfy the requirements when cloning non-admin dashboards), then we suggested you uninstall both the warm and hot copies of the pod.


## Fail over

If the "hot" system fails, the steps to take are.

- If possible: turn all actions off in the hot system using the UI.
    - Settings / Policies / Defaults / Global Defaults / Disable all actions = on
- Shut the hot system down completely (prevent it from restarting).
- Scale down the tbutil-hotwarm pod on the warm system using the command:
    - `kubectl -n {NAMESPACE} scale --replicas=0 deploy/tbutil-hotwarm`
- Turn actions on in the warm instance using the UI
    - Settings / Policies / Defaults / Global Defaults / Disable all actions = off

Now the warm system is managing your environment.


### Fail back

Once the "hot" is ready to be restarted, take these steps in this order..

- Turn actions off in the warm instance using the UI
    - Settings / Policies / Defaults / Global Defaults / Disable all actions = on
- Start the "hot" instance and verify that it is fully booted, including all the Turbonmic Pods.
    - Check that the system is fully functioning using the UI, but note: if "Disable all actions" is on then no actions will be seen.
- Turn actions on in the "hot" instance (if they are currently off).
    - Settings / Policies / Defaults / Global Defaults / Disable all actions = off
- Re-Start the tbutil-hotwarm pod on the warm system using the command:
    - `kubectl -n {NAMESPACE} scale --replicas=1 deploy/tbutil-hotwarm`
- If your use-case involves mirroring dashboards created by users other than the administrator, then make sure the tbutil-hotwarm pod is present and running on the hot instance too. If it's not, then re-install it and re-run the configuration step from the warm (see the instructions above).


### Single-shot mode.

An increasinly common request is for a mechanism to migrate configuration between two V8 instances, potentialy of different versions. Whilest that is not what this tool was originally designed for, it can aid in that task. The approach to take is outlined below.

We call this "single-shot" mode because the intention, in this use case, is not to run the logic regularly on a timer but to run it by hand for the purpose of performing a one-off migration.

1. Install the new target instance, supply it with a license and administrator password but DO NOT configure any targets. The version of the new instance should be the same (or later) than the version of the original instance (you cannot "downgrade" using this tool).
2. Bring the older of the two instances into line with the newer in terms of version by applying the required update and allow it to come all the way back up. Then verify that the update has "taken" correctly and resolve any issues before proceeding.
3. Install the HOT-WARM tool as described in this document, defining the new (currently empty) instance as the "warm" and the original (fully populated) version as the "hot".
4. Configure the tool as described in this document but when the "hot-warm-setup" script asks about the time for scheduled execution answer "N" for "never".
5. Run the following command in the warm (new) instance's pod (replacing the text HOT_IP with the hot (source) instance's IP address)..
   - `/bin/sh /usr/local/scripts/hot-warm-cronjob.sh HOT_IP`
6. Log in to the warm (new) instance's UI and fill out the credential secrets (eg: passwords) for all the targets and wait for them to validate and discover - this could take a couple of hours (or more) for large infrastructures.
7. Once discovery is fully complete, repeat step 5 to migrate groups and other elements that could not be built first time round because of the non-validated targets.
8. Immediately repeat step 5 again if you have any "scoped" targets (like SMTP, SqlServer, etc). Then use the UI to update their credentials (if any) and wait for ALL the targets to validate and complete their discovery.
9. Finally: once all the targets have validated and discovered, run step 5 one last time.
10. Review the log file (but note that it is expected that the earlier runs will all report errors - you should focus on errors reported for the last run only).
11. Manually configure any action scripts or other integrations to refer to the new instance.
12. Check and check again that the new instance configuration is correct (allowing for the fact that no actions will be generated yet).
13. Once you are happy with the results of the migration, follow the "fail over" instructions, above to cause the new instance to become the master.


## Administration tasks


### 1: Reviewing the Log file.

The mechanism writes details of its progress (and any errors and warnings) to the file `/home/tbutil/hot-warm.log` in the warm system's pod. Review this from time to time to check for issues.


### 2: Running the full sync in real time.

If you want to run the hot/warm sync logic immediately rather than waiting for the cron job to come round you can do it by executing the following commands in the warm instance pod..

```bash
cd
/bin/sh /usr/local/scripts/hot-warm-cronjob.sh
```

The command will not display any output but will write to the log file which you can review after running it (see above).

*Note: If you have a custom version of the hot-warm-cronjob.sh script saved in /home/tbutil then use the path name of that script instead.*


### 3: Running the import phase by hand.

If you need to re-run the import for any reason, then use the following commands in the warm instance pod..

```bash
cd
tbutil import into warm -config /usr/local/config/hotwarm.json data.d
```

*Note 1: If you have a custom version of the hotwarm.json file in /home/tbutil then use the path name of that file instead.*


### 4: Importing from a previous extract.

*Note: this feature was introduced in version 2.0j of tbutil and will not work with earlier versions.*

The tool retains five copies of the extract directory. The directory "data.d" is the most recent, "data.1" is the previous one, "data.2" is that one before that. etc. You can list these and see the date/time when they where created by running the running these commands in the warm instance pod..

```bash
cd
ls -ld data.*
```

If you want to import from one of the earlier extracts by hand then run the command described in "Running the import phase by hand", above but replace the directory name "data.d" with "data.1", "data.2", "data.3" or "data.4" as appropriate.


### 5: Pausing / restoring the mechanism.

*Note: this feature was introduced in version 2.0j of tbutil and will not work with earlier versions.*

If you wish to stop the mechanism running for a while, just create the file `/home/tbutil/PAUSE-HOT-WARM` in the warm instance's pod. The following commands (executed in the pod) will do that..

```bash
cd
touch PAUSE-HOT-WARM
```

To allow the mechanism to run from the next time its cron job executes, just delete the file again by running the following commands in the warm instance pod..

```bash
cd
rm PAUSE-HOT-WARM
```


### 6: Changing Turbonomic instance passwords.

If you change the password of the admin user configured for the warm instance, then you need to supply the new password to the tool by running the following command in the warm instance pod..

```bash
tbutil save local credentials
```

If the password changes in the hot instance and you are NOT copying dashboards created by users other than the administrator (and so have no slave copy of the pod in the hot instance), then run the following command in the warm instance pod..

```bash
tbutil @hot save local credentials
```

If the password changes in the hot instance and you are copying dashboards created by users other than the administrator (and so have a slave copy of the pod in the hot instance), then run the following commands in the warm instance pod..

```bash
hot tbutil save local credentials
```

*Note: If your installation uses a release prior to 2.0j, then you will need to execute a shell in the hot instance pod and run `tbutil save local credentials` from there to change the hot instance password in the slave-pod style of deployment (the "hot" command was introduced in 2.0j).*


### 7: Restarting the mechanism after updating the Turbonomic release.

If you update the version of your Turbonomic (or CWOM) instances you may well find that the tbutil-hotwarm pod has been terminated. If this happens, you will need to run the following command on the warm instance (and the hot, if you have configured full dashboard backup)..

```bash
kubectl -n {NAMESPACE} scale deploy/tbutil-hotwarm --replicas=1
```
