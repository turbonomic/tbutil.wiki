# TbUtil HealthCheck POD [Proof-of-concept]

- Version: 2.0o / Tue 22 Feb 08:52:42 GMT 2022
- By: Chris Lowth
- Status: Early proof of concent (for use by Turbonomic field staff only).


## Installation

Follow [these instructions](https://github.com/turbonomic/tbutil/wiki/K8S-INSTALL) using the text "`healthcheck`" as the flavour name.

## Running the tool

Once installed...

1. If you're not already running a shell in the tbutil-healthcheck pod then start one..
    - `kubectl exec -ti deploy/tbutil-healthcheck -- /bin/bash`
2. Set up the tbutil credentials (answer the questions the command asks)
    - `tbutil save local credentials`
3. Move to the "xl-healthcheck" folder by running the command.
    - `cd xl-healthcheck`
4. Run the script by running the following command and answering the questions.
    - `sh run.sh`

The script will ask you for a PIN number (which changes every day). Contact chris.lowth@turbonomic.com with brief details about the customer's installation and your reasons for wanting to run the tool to obtain the current PIN code.

The script can take quite a long time to run, so wait until the message appears to say that it is finished.

If all went well, a small web server will start in the POD that allows you to browse an HTML version of the document or download the Word version using your browser. See the information displayed on the screen when the tool finishes for details of the URL to use.

The tool will wait for you to press the /return/ key when it is finished. When you do, it will delete the created files from the OVA's /tmp folder and shut the web server down. At this point you can exit the POD and delete it (see below).

If (and only if) you are using a "Turbonomic OVA" deployment, then the report document will also have been copied to the /tmp folder of the OVA itself, so exit from the POD and check that it's arrived using these commands:

- `exit`  (to escape from the pod).
- `ls -l /tmp`   (to see the contents of the directory).

You should also see the file `healthcheck-report.docx` there with a current time stamp.

Download this from "/tmp" onto your laptop using your favourite SCP tool (as normal) and view using "MS Word".

There should also be a file called `healthcheck-diags.tgz` there. This is the file to send to me if you feel that something has gone wrong.


## Uninstalling and Deleting

Refer to the sub-section "Deleting the K8S resources" of [these instructions](https://github.com/turbonomic/tbutil/wiki/K8S-INSTALL).
