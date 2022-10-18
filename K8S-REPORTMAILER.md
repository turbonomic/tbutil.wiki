# TBUtil Report Mailer

| Label          | Value       |
| -------------- | ----------- |
| Date           | 18 Oct 2022 |
| Author         | Chris Lowth - chris.lowth@turbonomic.com |
| TBUtil version | 3.0g |

This page describes how to install and configure the TBUtil ReportMailer Pod

## Tested versions

The following table lists the Turbonomic versions that have been released in the last couple of years along with the included Grafana version. It indicates which combinations the tool is __expected__ to work against. Note that it __cannot be used__ with Turbonomic versions before 8.2.6 (or Grafana 8.0.6).

| Turbonomic Version Range | Grafana Version | Expected to work? |
| ------------------------ | --------------- | ----------------- |
| 8.0.0 .. 8.1.0           | 7.1.1           | N                 |
| 8.1.1 .. 8.1.2           | 7.3.4           | N                 |
| 8.1.3 .. 8.2.5           | 7.3.8           | N                 |
| 8.2.6 .. 8.4.2           | 8.0.6           | Y                 |
| 8.4.3 .. 8.5.6           | 8.3.2           | Y                 |
| 8.5.7 .. 8.6.2           | 8.3.9           | Y                 |
| 8.6.2 .. 8.6.3           | 8.5.3           | ?                 |
| 8.6.4 .. 8.6.6           | 8.5.12          | ?                 |

The tool has been tested against the following version combinations in our lab:

| Turbonomic Version | Grafana Version |
| ------------------ | --------------- |
| 8.3.0              | 8.0.6           |
| 8.4.3              | 8.3.2           |
| 8.5.4              | 8.3.2           |
| 8.5.7              | 8.3.9           |
| 8.6.0              | 8.3.9           |
| 8.6.1              | 8.3.9           |
| 8.6.2              | 8.3.9           |
| 8.6.4              | 8.5.12          |


## Installing on Single-node OVA deployments

### 1. Configure the email server details

Use the Turbo UI (if not already done).

- Open the "Settings" view
- Click on the "Email Settings" icon.


### 2. Download the ZIP file

Use the link below and copy the file to the /tmp directory of the Turbonomic instance.

```
https://github.com/turbonomic/tbutil/releases/download/v3.0g/tbutil-reportmailer-k8s-3.0g.zip
```

NB: If you use "curl" to download the file then you should first "cd" to "/tmp". Then you **must** use both the "-L" and "-O" options, like this..

```
cd /tmp
curl -L -O {URL-GOES-HERE}
```

Place the downloaded file in the /tmp directory of your Turbonomic instance.

**Do NOT jump ahead to unzipping the file yet**, particularly if you are updating an older version.


### 3. SSH-Login to the instance as user "turbo".

- Use PUTTY or your preferred equivalent.
- Connect to the Turbonomic instance.
- Size the window to occupy the full screen.
- Log in to the Turbonomic system as user "turbo".
- Note: If your system does not permit logging in as "turbo" directly, then log in using a permitted account and then switch to "turbo" using the command..
    - `sudo su -l turbo`

- Ensure that your working directory is set to the user's home.
    - `cd`


### 4. Delete previous version

If you are updating an earlier version of the pod, you need to delete the original BEFORE unzipping or deploying the new one. Your configuration should NOT be lost in the process.

(This assumes that you kept the files used when you deployed the previous version).

Execute the following commands..

```
cd
sh deploy-tbutil-reportmailer-3.0g.sh -u
```

If you want to delete the configuration of reports, credentials etc, then replace the lower case "-u" with an uppercase "-U" in the second of those commands (this would be the case when you wish perform a clean installation).

You can skip this "delete" step if the POD is not already installed.


### 5. Unzip the downloaded file on the Turnonomic instance.

Run the following commands (NB: dont forget the "cd" which places you in the turbo user's home directory - that's important).

```
 cd
 unzip /tmp/tbutil-reportmailer-k8s-3.0g.zip
```


### 6. Create the "tbutil" Kubernetes namespace.

Run the command:

```
 kubectl create namespace tbutil
```

If the namespace already exists, you'll see the following error message - You can ignore it.

```
Error from server (AlreadyExists): namespaces "tbutil" already exists
```


### 7. Create the required YAML files and installation script.

Run the following commands in the order shown (dont forget the initial "cd")..

```
 cd
 chmod +x yamlmaker
 ./yamlmaker
```

Answer the questions as follows:
   - **Flavour**: Grafana Report Emailer
   - **Version**: 3.0g
   - **Namespace**: tbutil
   - **Repository**: No reachable repository
   - **Timezone**: Etc/GMT (or chose your local one)


### 8. Deploy the POD and supporting elements.

Run the commands:

```
 cd
 sh deploy-tbutil-reportmailer-3.0g.sh -i
```

The command may ask you for some information.:
- Unlock key (but only if one hasnt already been installed).
   - Follow the instructions the tool displays about creating and entering this key.
- Turbonomic user credentials (used to access the UI and reports).
   - **User name**: administrator (or other user with administrator or advisor rights)
   - **Password**: the user's password

The interactive `configure` tool will then be launched to allow you to define the initial set of reports and CSV data you wish to extract and send.

Hints for using the configuration editor tool..

- use the information in the lower help window to guide you.
- you can use the "Contol-X" key on any of the fields in the individual report configuration form to view detailed information about it.
- when creating or editting a report configuration, consider using the "URL Wizzard" (press Control-U) to help populate some of the fields from the URL which you cut-and-paste from the report viewed in Grafana itself.
- leaving the time range (or user variables) blank for reports that support them will cause the report's defaults to be used.
- the configuration is saved to file only when you exit the tool (not when you select "save" on an individual report configuration).

If you need to re-run the configurator tool, start a "bash" session in the pod and run the comand "configure". See the "Shell commands you might find useful" section below for more details.


### 9. Keep the files.

Do not delete the yaml and script files that `yamlmaker` created for you - you will need them if you want to delete the pod later (for example: to update it or delete it when the new reporting features are added to the core product).


## Deleting the POD.

If you want to delete the POD but keep the configuration, then run the following commands..

```
cd
sh deploy-tbutil-reportmailer-3.0g.sh -u
```

If you want to delete the configuration as well, then use a capital "-U" instead of the lower case shown above. This option would be used when removing the entirely when it is no longer required or when a clean install is required.

Note that this approach assumes that you have kept the files created in the installation phase.


## Installing on other deployment types.

Refer to the Generic TBUtil pod installation instuctions at [K8S-INSTALL](K8S-INSTALL) but note:

- Use the flavour name "reportmailer".
- The steps for installing the unlock key and defining credentials are started for you automatically when you run the "deploy-tbutil-reportmailer-3.0g.sh" script, and they dont need to be re-run.


## Shell commands you might find useful.

All of these need to be run INSIDE the POD. You can get there by running two commands..

First:

```
kubectl -n tbutil get pods
```

Then:

Make a note of the full name of the tbutil-reportmailer pod, and then use that name in place of `{POD-NAME-HERE}` in the following command:

```
kubectl -n tbutil exec -ti {POD-NAME-HERE} -- bash
```

Once you're "inside" the POD, then you can use it's shell commands. Here are some you might find useful:

- Exit the POD and return to the OVA base system (most of the commands that follow wont now work).
   - `exit`
- Set your working directory back to the default location.
   - `cd`
- Check the validity of the TBUtil unlock key.
   - `tbutil -V`
- Apply an unlock key (only if not already done)
   - `tbutil unlock`
- Save the Turbonomic admin username and password.
   - `tbutil save local credentials`
- Check the credentials and connection with the Turbonomic instance.
   - `tbutil ping -user`
- Test the email configuration by sending a small sample email to a specified email address.
   - `email-test {email-address}`
- Review and change the configuration of reports to extract and send (including recipient emails and timings).
   - `configure`
- List the defined configuration block names.
   - `jq keys $HOME/config.json`
- Manually edit the configuration JSON file (note: any edits you make will be undone next time you run `configure`). I dont recommend this unless you are both a "vi" and a "json" expert
   - `vi $HOME/config.json`
- Review the scheduling configuration (get a cron listing).
   - `crontab -l`
- Check the date, time and timezone configured for the POD.
   - `date`
- View the time zone in the format you entered it when using `yamlmaker`.
   - `echo $TZ`
- Manually edit the cron scheduling configuration (note: any edits you make will be undone next time you run `configure`). I dont recommend this unless you are both a "vi" and a "cron" expert
   - `crontab -e`
- Extract and send a report immediately (using the configuration block name you defined using `configure`).
   - `send-reports {report_name}`
- Extract a report immediately (using the configuration block name you defined using `configure`) but dont email it.
   - `send-reports -n {report_name}`

## Internals

This is not a one-for-one replacement of Grafana's report scheduling and emailing feature. It works by browsing the Grafana UI using a "headless" chrome browser and either selecting the "print to pdf" function or "extract to csv" once the page is populated.

It is built on the foundation of Alpine Linux, "TBUtil" and it's companion "ChomeDP" and "SMTP" plugins.

Scheduling is provided by the POD's "cron" daemon.


## Known limitations and issues.

- If a report panel takes more than 10 minutes to fill, then it will be included in the report PDF with no data.
- If a report is too wide to fit the configured PDF page, it will be truncated (the detail off the right hand edge of the page will be discarded).
- Panels in most reports will "flow" in a PDF in the same way as they do in the UI. Ie: Grafana does not move panels onto other rows if they overflow the page size.
- PDF documents are creating using Chrome's "print to pdf" feature which sometimes adds redundant blank pages at the end.
- Each PDF and CSV file will be sent in a separate email - even if multiple extracts are scheduled to run at the same time and be sent to the same recipients.
- Use of a small PUTTY (or other ssh) window can cause the interactive tools, yamlmaker and configure, to misbehave. If possible: run PUTTY or equivalent in a full-screen window.
