

# Installing TbUtil PODs (on off-line OVA)

- **On single-node OVA deployments**
- **Without using a container repository**


---

| Info | Value |
| ---- | ----- |
| Date | 29 Mar 2023 |
| Author | Chris Lowth - christopher.lowth@ibm.com |
| TBUtil Version | 3.0i |

***Note: In the following instructions, the string "{FLAVOUR}" should be replaced by the relevant flavour name (from the "Name" column of the "Container Flavours" table below).***

TBUtil is a command-line utility for accessing various features of Turbonomic/CWOM. It also includes a customised JavaScript 5 programming environment to allow users to develop custom scripts and reports.

TBUtil is available as a download for installation into Linux, Windows or MAC (Darwin) 64 bit platforms or as a set of pre-defined docker containers for installation into the "turbonomic" Kubernetes namespace.

This document describes how to install the pre-defined container pods into single-node OVA deployments of Turbonomic using the Linux shell
 without using a container repository
.

For information on installing TbUtil into other styles of Turbonomic Kubernetes deployments, refer to [this page](K8S-INSTALL).

If you want to install directly into the OVA or onto your laptop or desktop, then refer to [this page](QUICK-INSTALL) instead.


## Container Flavours

A number of flavours of TBUtil container are available. They are all based on the "Alpine"  container but include variations of TBUtil features as required, and so vary in size.

The following flavours are currently available:

| Name | Description |
| ------- | ----------- |
| base | A basic TBUtil installation with no plugins or other extended features. This forms the basis of all other flavours. |
| [actionscripts](K8S-ACTIONSCRIPTS) | This adds some skeleton action scripts (and an openssh server) to the base flavour. You can use this as the starting point for building your own real actions script integrations. |
| [adoption](K8S-ADOPTION) | A TBUtil container with the features needed to generate an Adoption Review document, and others (for use by the Turbonomic field team). |
| [chromedp](K8S-CHROMEDP) | An experimental TBUtil container with features that allow a headless Chrome browser to be controlled. This can be used to extract PNG images of Turbonomic UI widgets - etc. This is quite a big pod because it includes the "chromium" browser package. |
| [flexera](K8S-FLEXERA) | A TButil container with features for extracting VM, Host and Cluster details into CSV files that can be imported into Flexera. |
| [reportmailer](K8S-REPORTMAILER)| A TbUtil container with features to extract and mail PDFs of Grafana reports or CSVs extracted from report tables. |
| [hotwarm](K8S-HOTWARM) | A TBUtil container with features for hot/warm standby backup of the Turbonomic system. |
| full | All the above the features (except "adoption"), merged into a single container. Note: if you want to use the "chromedp" plugin, then you will need to add the "chromium" package to the pod. It is omitted from the standard pod in order to reduce its size. |



## Prerequisites.

In order to install a TbUtil pod you will need:


- the zip file for the flavour (containing both the yamlmaker and the container image) - see the table below.


In order to run the software in the pod, once installed, you will need:
- 
- Knowledge of the administrator credentials for the Turbonomic instance.
- For the "adoption" POD: the PIN code for the day.

## Download the software





1. Download the `tbutil-{FLAVOUR}-k8s-3.0i.zip` file by clicking on the relevant entry in the "Zip File" column in the table below. This should download it onto your laptop/desktop system.


   | Flavour | Zip File | Check Sum |
   | ------- | -------- | --------- |
   | base | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-base-k8s-3.0i.zip) | <span style="color: orange">fa64ec05e5580f0a042bdf916f7cea70</span> |
   | actionscripts | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-actionscripts-k8s-3.0i.zip) | <span style="color: orange">82d4ceb8e9c057cdd0c871f8761f6e56</span> |
   | adoption | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-adoption-k8s-3.0i.zip) | <span style="color: orange">033b22c65dc6c5528199a7afe8448ffc</span> |
   | chromedp | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-chromedp-k8s-3.0i.zip) | <span style="color: orange">848bfcbb37f48e0c22e36afbc90fe5b3</span> |
   | flexera | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-flexera-k8s-3.0i.zip) | <span style="color: orange">a1d98a76f7ca582a5c9c8ea5ccb7cf32</span> |
   | hotwarm | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-hotwarm-k8s-3.0i.zip) | <span style="color: orange">58aa38e60967ddb68a0c4ccda6940eb7</span> |
   | reportmailer | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-reportmailer-k8s-3.0i.zip) | <span style="color: orange">cd8e60aa242e2631c4e8df318d60b25e</span> |
   | full | [click here](https://github.com/turbonomic/tbutil/releases/download/v3.0i/tbutil-full-k8s-3.0i.zip) | <span style="color: orange">a66be4ec1d13454b4ae65f6675149d6c</span> |


2. Copy the downloaded zip file from there into the `/tmp` directory on the Turbonomic OVA system using WinSCP (on Windows), scp or sftp (on Linux or MAC) or your preferred equivalent.

3. Log in to the Turbonomic system as user "turbo" using SSH (the popular free "putty" app is a good tool for this for windows users). If your system does not permit logging in as "turbo" directly, then log in using the permitted account and the switch to "turbo" using the command..
    - `sudo su -l turbo`

4. Ensure that your working directory is set to the user's home.
    - `cd`

5. Check that the file has been downloaded properly by comparing its check sum with the value shown in the table above. You can get the checksum value for the file by running the md5sum linux command like this..
    - `md5sum /tmp/tbutil-{FLAVOUR}-k8s-3.0i.zip`

6. Unzip the file using the `unzip` command. This will create some new files in the current directory (including the container image and linux yamlmaker binary). The command to use is..
    - `unzip /tmp/tbutil-{FLAVOUR}-k8s-3.0i.zip`
























## Installing the K8S components.

1. Run the [yamlmaker](yamlmaker) tool.

   - Execute the yamlmaker tool by running the command
      - `- ./yamlmaker`

   - The following questions will be asked..
     | Question    | Notes |
     | ----------- | ----- |
     | Pod Flavour | Press the space bar and select the flavour of pod you wish to install (if not the one already selected). |
     | TBUtil Pod Version | enter "3.0i" or other TbUtil version if needed (you normally dont need to change this). |
     | Name space  | Press the space bar to select the name space. Selecting "turbonomic" will arrange for the POD to be installed in Turbonomic's home name space. If the namespace "tbutil" exists, you can select that as an alternative. |
     | Contaimer image repository  | Press the space bar to select the repository to use.<br>Select **"No Reachable Repository"**. |
     | Timezone    | Press the space bar to select the desired timezone. Note that GMT and UTC timezones are in the "Etc" category (eg: Etc/UTC). |
   - You can use the following keys when using [yamlmaker](yamlmaker)..
     | Key | Description |
     | --- | ----------- |
     | Tab or Down arrow | Move to next field |
     | Up arrow | Move to previous field |
     | Space | Open the selector list (if any) for the current field or select the highlighted selection. |
     | Enter | Open the selector list (if any) for the current field or select the highlighted selection or button. |
   - Select the "SAVE" when all questions have been answered.
   - This will create one or more yaml files, a shell script file and potentially display some warning messages (which you should read and take action on).

2. Review the created yaml files and make any required edits (including those mentioned in the warnings displayed by the tool). The files that are created will be listed against the message "`**** Written: `" displayed when the tool finishes. There are two possible files to check, depending on your answers to the questions and the status of the K8S cluster..
   - `deploy-tbutil-{FLAVOUR}-3.0i.yaml`
   - `pv-tbutil-{FLAVOUR}-3.0i.yaml`


3. Run the created shell script file to apply the yaml files to the K8S cluster.
   - `sh deploy-tbutil-{FLAVOUR}-3.0i.sh -i`

4. Check the status of the pod using the following command (where {NAMESPACE} should be replaced with "turbonomic" or "tbutil", depending on the answer you gave to the namespace question asked by [yamlmaker](yamlmaker)).
   - `kubectl get pods -n {NAMESPACE}`

5. Open the bash shell in the pod using the commands:
   - `kubectl -n {NAMESPACE} exec -ti deploy/tbutil-{FLAVOUR} -- /bin/bash`
   - If that reports that the `deploy/..` syntax is not supported in your kubectl version, then try..
      - `pod=$(kubectl -n {NAMESPACE} get pods | awk '/tbutil-{FLAVOUR}/ {print $1}')`
      - `kubectl -n {NAMESPACE} exec -ti "$pod" -- /bin/bash`

> For example (for the 'hotwarm' flavour deployment)..
> <pre>
> [turbo@node1 ~]$ <b>kubectl -n turbonomic exec -ti deploy/tbutil-hotwarm -- /bin/bash</b>
> 
> TBUTIL: Unsupported Software, Copyright (C) IBM Turbonomic {2018..2023}
> GIT Tag     : 3.0i
> Commit Hash : 4737d333f43b757941809c33ecc0ab409bfa7a50
> Commit Time : 2023-03-29 10:16:47 +0100
> Build Time  : : 2023-03-29 10:20:03 +0100
> 
> tbutil@tbutil-hotwarm-85df445bfb-nzqv6:~ $ </pre>

Now you are ready to run through the flavour-specific set up steps (click on the relevant link in the left-hand column of the "container flavours" table at the top of this page for more details).


## Uninstalling the pod.

This section describes how to uninstall the POD and related resources, if you wish to do so.

Please refer to the pod-specific documentation for any steps required BEFORE uninstalling the pod itself. Once you have performed the suggested steps (if any) then you can either uninstall the pod completely, or just scale the relevant K8S deployment down to zero replicas (which will allow you to scale it back up if desired, later).


### Option 1: Scaling the deployment to zero replicas.

Run the command..

```
kubectl -n {NAMESPACE} scale deploy tbutil-{FLAVOUR} --replicas=0
```

Where "{NAMESPACE}" should either be "turbonomic" or "tbutil" depending on how you originally installed it.


### Option 2: Deleting the K8S resources.



If you installed using the 2.0m (or later) release of the tbutil pod, then run the command ...

```
sh deploy-tbutil-{FLAVOUR}-3.0i.sh -u
```

This deletes the deployment, pod and other elements but leaves the created PV in placed (if one was created). If you want to delete the PV as well then use a capital "-U" instead of lower case "-u", like this..

```
sh deploy-tbutil-{FLAVOUR}-3.0i.sh -U
```

Note: some pod flavours do not support the capital-U option because they do not use a persistent volume (PV).

If you installed using an earlier release, then run `kubectl delete -f FILENAME.yaml` for each of the .yaml files you used (or [yamlmaker](yamlmaker) created) at installation time. In this case, you need to delete the deployment BEFORE deleting the PV (if any).


