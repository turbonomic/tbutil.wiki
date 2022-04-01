# TbUtil HealthCheck POD

- Version: 2.0s / Fri  1 Apr 10:20:21 BST 2022
- By: Chris Lowth
- Status: Available for Testing (for use by Turbonomic field staff only).


## Pre-Requisites.

Before running the tool, confirm that you have..

- Either the pod image zip file (for off-line installations) or a recent copy of the `yamlmaker` tool (for on-line installations).
    - This is quite large, so it could be worth asking the customer to do the download in advance.
- A TbUtil unlock key string.
- The tool's PIN code for the day you are going to run it (email chris.lowth@turbonomic.com in advance with brief details about the customer).

The links for downloading the zip file or yamlmaker tool and for getting an unlock key are included in [these instructions](K8S-INSTALL).


## Installing the tool POD.

Follow [these instructions](K8S-INSTALL) using the text "`healthcheck`" as the flavour name.


## A note about the namespace used.

In the following instructions, "NAMESPACE" should be replaced with "turbonomic" or "tbutil", depending on the answer you gave when you ran the `yamlmaker` tool during the installation.


## Using a customer logo image.

If you provide a suitable image file containing the customer's logo, this can be embedded in the cover page of the document. You can do this in one of two ways..

- Copy the image into the tool's directory structure - in which case it can be embedded automatically.
- Apply the image to the created MS Word document by hand after it has been created.

You should follow the steps below before running the tool for the first of these two options (I'll assume you know enough about using "Word" to use the second option without needing additional instructions).

If you do not have a logo image available, or you choose to follow the second option (copying it into the doc by hand) then leave the "logo image file" field of the form blank when you run the tool.

To use the first option ...

1. Locate a suitable image.
    - It SHOULD not be a particularly large file (1Mb is about right).
    - It MUST be one of the following formats .png, .jpg, jpeg or .gif.
    - It MUST be named "logo.png", "logo.jpg", "logo.jpeg" or "logo.gif".
    - The extension MUST be one of the four above and MUST be right for the file format.
    - It will be resized to 502px wide and 300px high - so aim to use am image with similar dimensions.
    - It will be mounted on a pure white background, so an image which also has a pure white background will look best.
2. If you will be running the tool on an OVA Turbonomic/CWOM installation then copy the file to the /tmp directory of the OVA.
3. If you are NOT going to run on an OVA installation, then copy the file to the /tmp directory of pod using `kubectl cp` like this..
    - `kubectl -n NAMESPACE get pods` (note the full pod name)
    - `kubectl -n NAMESPACE cp LOGO-FILE-NAMEHERE FULL-POD-NAME-HERE:/tmp/LOGO-FILE-NAME-HERE`
    - For example: `kubectl -n tbutil cp logo.png tbutil-healthcheck-64ff4895d9-jzj89:/tmp/logo.png`
4. When you run the tool, it should find the logo file and fill it's path name in the form for you. But if not - type it in yourself. For example
    - `/local-tmp/logo.png` (on an OVA installation)
    - `/tmp/logo.png` (on a non-OVA installation)


## Running the tool

Once installed...

1. If you're not already running a shell in the tbutil-healthcheck pod then start one..
    - `kubectl -n NAMESPACE exec -ti deploy/tbutil-healthcheck -- /bin/bash`
2. Set up the tbutil credentials (answer the questions the command asks)
    - `tbutil save local credentials`
3. Move to the "xl-healthcheck" folder by running the command.
    - `cd xl-healthcheck`
4. Run the script by running the following command and answering the questions it asks.
    - `sh run.sh`

The script can take quite a long time to run, so wait until the message appears to say that it is finished.

If all went well, a minimal web server will start in the POD that allows you to browse an HTML version of the document or download the Word version using your browser. See the information displayed on the screen when the tool finishes for details of the URL to use. Note that this web server is not secured (no password or encryption) so you should probably shut it down when you have finished downloading the report.

The tool will wait for you to type the word "finished". When you do, it will shut the web server down. At this point you can exit the POD and delete it (see below).

If (and only if) you are using a "Turbonomic OVA" deployment, then the report document will also have been copied to the /tmp folder of the OVA itself, so exit from the POD and check that it's arrived using these commands:

- `exit`  (to escape from the pod).
- `ls -l /tmp`   (to see the contents of the directory).

You should also see the files `healthcheck-report.docx` there with a current time stamp.

Download the one you want from "/tmp" onto your laptop using your favourite SCP tool (as normal) and view using "MS Word".

There should also be a file called `healthcheck-diags.tgz` there. This is the file to send to me if you feel that something has gone wrong.


## Editting section headers and summary widgets

The created document uses embedded PNG images for the section titles and the widgets on the summary page. These cannot easily be modified without exporting them and editting using an external image editor.

Howerver, the tool also creates an experimental version of the document that has these elements converted to equivalent editable "Shape" elements. This version of the document is called `report_e.docx` and you can download it using the mini web page created at the end of the process, or from the file `healthchech-report_e.docx` in the /tmp directory of the OVA if you are running on an OVA instance.

On the whole, I would recommend using the non-experimental version unless you have a specific need to edit the relevant document elements.


## Uninstalling and Deleting

Refer to the sub-section "Deleting the K8S resources" of [these instructions](K8S-INSTALL).

But note:

- The capital "-U" option for the deploy-tbutil-healthcheck.sh command is not supported for the healthcheck pod because it does not create a PVC. You will need to use lower case "-u" instead.
- Uninstalling the POD does not delete the created files from the /tmp directory of the OVA (if you are running on an OVA system).
