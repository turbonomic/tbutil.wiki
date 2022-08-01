# TBUtil Report Mailer

| Label          | Value       |
| -------------- | ----------- |
| Date           | 1 Aug 2022 |
| Author         | Chris Lowth - chris.lowth@turbonomic.com |
| TBUtil version | 2.1a |


This page describes how to install and configure the TBUtil ReportMailer Pod


## On Single-node OVA deployments

1. Configure the email server using the Turbo UI.

2. Download the ZIP file from the link below to the /tmp directory of the Turbonomic instance.
```
   https://github.com/turbonomic/tbutil/releases/download/v2.1a/tbutil-reportmailer-k8s-2.1a.zip
```

   NB: If you use "curl" to download the file, you **must** use both the "-L" and "-O" options, like this..
```
   curl -L -O {URL-GOES-HERE}
```

3. SSH into the instance as user "turbo". Use PUTTY or your preferred equivalent. Size the window occupy the full screen.

4. Unzip the downloaded file on the Turnonomic instance by running these commands..
```
    cd
    unzip /tmp/tbutil-reportmailer-k8s-2.1a.zip
```

5. Create the "tbutil" Kubernetes namespace by running the command:
```
   kubectl create namespace tbutil
```

   You can ignore the following error message (if you see it):
```
   Error from server (AlreadyExists): namespaces "tbutil" already exists
```

6. Create the required YAML files and installation script by running the command:
```
   ./yamlmaker -P
```

   Answer the questions as follows:
      - **Flavour**: Grafana Report Emailer
      - **Version**: 2.1a
      - **Namespace**: tbutil
      - **Repository**: No reachable repository
      - **Timezone**: Etc/GMT (or chose your local one)

7. Deploy the POD and supporting elements by running the command:
```
   sh deploy-reportmailer.sh -i
```

   The command may ask you for some information.:
   - Unlock key (but only if one hasnt already been installed).
      - Follow the instructions the tool displays about creating and entering this key.
   - Turbonomic administrator UI credentials.
      - **User name**: administrator (or your equivalent)
      - **Password**: the user's password
   - The interactive `configure` tool will then be launched to allow you to define the reports and data you wish to extract and send. Follow the instructions displayed in the "Help" window.

8. Keep the files.

   I strongly recommend that you keep the yaml and script files that `yamlmaker` created for you - you will need them if you want to delete the pod later (for example: to update it).


## On other deployment types.

Refer to the Generic TBUtil pod installation instuctions at [K8S-INSTALL](K8S-INSTALL) but note:

- Use the flavour name "reportmailer".
- You **must** use the option "-P" when running `yamlmaker`.
- The steps for installing the unlock key and defining credentials are started for you automatically when you run the "deploy-reportmailer.sh" script, and they dont need to be re-run.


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
- Test the email configuration by sending a small sample email to a specified address.
   - `email-test {address}`
- Review and change the configuration of reports to extract and send (including recipient emails and timings).
   - `configure`
- List the defined configuration block names.
   - `jq keys $HOME/config.json`
- Manually edit the configuration JSON file (note: any edits you make will be undone next time you run `configure`). I dont recommend this unless you are both a "vi" and a "json" expert
   - `vi $HOME/config.json`
- Review the scheduling configuration (get a cron listing).
   - `crontab -l`
- Manually edit the cron scheduling configuration (note: any edits you make will be undone next time you run `configure`). I dont recommend this unless you are both a "vi" and a "cron" expert
   - `crontab -e`
- Extract and send all confgured reports immediately.
   - `send-reports`
- Extract and send a selected report immediately (using the configuration block name you defined using `configure`).
   - `send-reports {configuration_block_name}`

## Internals

This is not a one-for-one replacement of Grafana's report scheduling and emailing feature. It works by browsing the Grafana UI using a "headless" chrome browser and either selecting the "print to pdf" function or "extract to csv" once the page is populated.

It is built on the foundation of Alpine Linux, "TBUtil" and it's companion "ChomeDP" and "SMTP" plugins.

Scheduling is provided by the POD's "cron" daemon.


## Known limitations and issues.

- Chrome's "print to PDF" does not prevent panels spanning page breaks.
- If a report panel takes more than 10 minutes to fill, then it will be included in the report PDF with no data.
- If a report is too wide to fit the configured PDF page, it will be truncated (the detail off the right hand edge of the page will be discarded).
- Panels in the report will "flow" in a PDF in exactly the same way as they do in the UI. Ie: Grafana makes no attempt to move panels onto other rows if they eoverflow the page size.
- Each PDF and CSV file is sent in a separate email - even if multiple extracts are scheduled to run at the same time and be sent to the same recipients.
- Use of a small PUTTY (or other ssh) window can cause the interactive tools, yamlmaker and configure, to misbehave. If possible: run PUTTY or equivalent in a full-screen window.
