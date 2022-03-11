# Installing TBUtil PODs

| Info | Value |
| ---- | ----- |
| Date | 11 Mar 2022 |
| Author | Chris Lowth - chris.lowth@turbonomic.com |
| TBUtil Version | 2.0r |

TBUtil is a command-line utility for accessing various features of Turbonomic/CWOM. It also includes a customised JavaScript 5 programming environment to allow users to develop custom scripts and reports.

TBUtil is available as a download for installation into Linux, Windows or MAC (Darwin) 64 bit platforms or as a set of pre-defined docker containers for installation into the "turbonomic" Kubernetes namespace.

This document describes how to install the pre-defined container pods. If you want to install directly into the OVA or onto your laptop or desktop, then refer to [this page](QUICK-INSTALL) instead.


## Container Flavours

***Note: In the following instructions, the string "{FLAVOUR}" should be replaced by the relevant flavour name (from the "Name" column of the table below).***

A number of flavours of TBUtil container are available. They are all based on the "Alpine" 3.13.4 as build container but include variations of TBUtil features as required, and so vary in size.

The following flavours are currently available:

| Name | Description |
| ------- | ----------- |
| base | A basic TBUtil installation with no plugins or other extended features. This forms the basis of all other flavours. |
| [actionscripts](K8S-ACTIONSCRIPTS) | This adds some skeleton action scripts (and an openssh server) to the base flavour. You can use this as the starting point for building your own real actions script integrations. |
| [chromedp](K8S-CHROMEDP) | An experimental TBUtil container with features that allow a headless Chrome browser to be controlled. This can be used to extract PNG images of Turbo UI widgets - etc. This is quite a big pod because it includes the "chromium" browser package. |
| [flexera](K8S-FLEXERA) | A TButil container with features for extracting VM, Host and Cluster details into CSV files that can be imported into Flexera. |
| [healthcheck](K8S-HEALTHCHECK) | A TBUtil container with the features needed to generate a health-check document (for use by the Turbonomic field team). |
| [hotwarm](K8S-HOTWARM) | A TBUtil container with features for hot/warm standby backup of the Turbonomic system. |
| full | All the above the features (except "healthcheck"), merged into a single container. Note: if you want to use the "chromedp" plugin, then you will need to add the "chromium" package to the pod. It is omitted from the standard pod in order to reduce its size. |


## Off-Line installation process into an OVA deployment.

Off-line installation for an OVA deployment of Turbonomic is the process of deploying a TBUtil container POD into a Kubernetes environment that has no direct connection to the public (or private) docker hub.

1. Download the `tbutil-{FLAVOUR}-k8s-2.0r.zip` file by clicking on the relevant entry in the "Zip File" column in the table below. This should download it onto your laptop/desktop system.

   | Flavour | Zip File | Check Sum |
   | ------- | -------- | --------- |
   | base | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-base-k8s-2.0r.zip) | <span style="color: orange">38d4541e3a80b5a94f92600162685460</span> |
   | actionscripts | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-actionscripts-k8s-2.0r.zip) | <span style="color: orange">07eda7051e8197ab49936ad494bb57cb</span> |
   | chromedp | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-chromedp-k8s-2.0r.zip) | <span style="color: orange">d88f7a24c91007feed294a6b941466e3</span> |
   | flexera | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-flexera-k8s-2.0r.zip) | <span style="color: orange">7fb58cfc98abcddb8de83821b99ef12d</span> |
   | healthcheck | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-healthcheck-k8s-2.0r.zip) | <span style="color: orange">9c43633a4c0e3c12d0e78a479477b396</span> |
   | hotwarm | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-hotwarm-k8s-2.0r.zip) | <span style="color: orange">879018ea4a070059f2c1d732f08bb5e1</span> |
   | full | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0r/tbutil-full-k8s-2.0r.zip) | <span style="color: orange">d7d9f169192c5074dd424495f2002743</span> |

2. Copy the downloaded zip file from there into the `/tmp` directory on the Turbonomic OVA system using WinSCP (on Windows), scp or sftp (on Linux or MAC) or equivalent.

3. Log in to the Turbonomic system as user "turbo" using SSH (the popular free "putty" app is a good tool for this for windows users) and ensure that your working directory is set to the user's home.
    - `cd`

4. Check that the file has downloaded properly by comparing its check sum with the relvant value in the table above. You can get the checksum value for the file by running the md5sum linux command like this..
    - `md5sum /tmp/tbutil-{FLAVOUR}-k8s-2.0r.zip`

5. Unzip the file using the `unzip` command. This will create some new files in the current directory. The command to use is..
    - `unzip /tmp/tbutil-{FLAVOUR}-k8s-2.0r.zip`

Now, jump to the steps listed in the section "Installing the K8S components", below. When running the "[yamlmaker](yamlmaker)" tool you should select "No Reachable Repository" in answer to the question "Container image repository".


## On-Line installation process

On-line installation is the process of deploying the latest TBUtil container POD into a Kubernetes environment that has direct connection to the public docker hub via the internet, or access to a private repository into which the container image has been loaded.

1. Log in to the Turbonomic system as user "turbo" using SSH (the popular free "putty" app is a good tool for this for windows users).

2. Download the [yamlmaker](yamlmaker) tool into the `turbo` user's home directory on the OVA (or a location from which your local copy of the `kubectl` utility can be called to access your K8S cluster) using "`wget`", "`curl`" or equivalent. For example you could use one of..
   - `wget https://github.com/turbonomic/tbutil/releases/download/v2.0r/yamlmaker`
   - `curl -O -L https://github.com/turbonomic/tbutil/releases/download/v2.0r/yamlmaker`

3. Verify that the file downloaded correctly using the command below. Check that the message "`yamlmaker: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, stripped`" is displayed.
   - `file yamlmaker`

4. Make the `yamlmaker` tool executable.
   - `chmod +x yamlmaker`

Now, continue with the steps listed in the section "Installing the K8S components", below.


## Installing the K8S components.

1. If you need to log in to your K8S cluster in order to access the "turbonomic" namespace, then do so now (you do NOT normally need to do this on Turbonomic/CWOM OVA deployments).

2. Run the [yamlmaker](yamlmaker) tool.
   - If you use a tool other than "kubectl" to access your cluster (such as OpenShift's "oc") then run `yamlmaker` with the -k option like this..
      - `./yamlmaker -k KUBECTL-REPLACEMENT-TOOL-PATH-HERE`
   - Otherwise (including in Turbonomic OVA deployments), run `yamlmaker` with no options like this..
      - `./yamlmaker`
   - The following questions will be asked..
     | Question    | Notes |
     | ----------- | ----- |
     | Pod Flavour | Press the space bar and select the flavour of pod you wish to install. |
     | TBUtil Pod Version | enter "2.0r" or other TbUtil version if you wish. |
     | Name space  | Press the space bar to select the name space. Selecting "turbonomic" will arrange for the POD to be installed in Turbonomic's home name space. If the namespace "tbutil" exists, you can select that as an alternative. |
     | Contaimer image repository  | Press the space bar to select the repository to use. If you choose "other reachable repository", then you wil need to edit the generated yaml file to update it with the details. Choose "no repository" for an off-line installation. |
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

3. Review the created yaml files and make any required edits (including those mentioned in the warnings displayed by the tool). The files that are created will be listed against the message "`**** Written: `" displayed when the tool finishes. There are two possible files to check, depending on your answers to the questions and the status of the K8S cluster..
   - `deploy-tbutil-{FLAVOUR}.yaml`
   - `pv-tbutil-{FLAVOUR}.yaml`

4. Run the created shell script file to apply the yaml files to the K8S cluster.
   - `sh deploy-tbutil-{FLAVOUR}.sh -i`

5. Check the status of the pod using the following command (where {NAMESPACE} should be replaced with "turbonomic" or "tbutil", depending on the answer you gave to the namespace question asked by [yamlmaker](yamlmaker)).
   - `kubectl get pods -n {NAMESPACE}`

6. Open the bash shell in the pod using the commands:
   - `kubectl -n {NAMESPACE} exec -ti deploy/tbutil-{FLAVOUR} -- /bin/bash`
   - If that reports that the `deploy/..` syntax is not supported in your kubectl version, then try..
      - `pod=$(kubectl -n {NAMESPACE} get pods | awk '/tbutil-{FLAVOUR}/ {print $1}')`
      - `kubectl -n {NAMESPACE} exec -ti "$pod" -- /bin/bash`

> For example (for the 'hotwarm' flavour deployment)..
> <pre>
> [turbo@node1 ~]$ <b>kubectl -n turbonomic exec -ti deploy/tbutil-hotwarm -- /bin/bash</b>
> 
> TBUTIL: Unsupported Software, Copyright (C) Turbonomic 2018,2019,2020,2021,2022
> GIT Tag     : 2.0r
> Commit Hash : 54e73afb121e1396997c3f1b7b01b5694d42a547
> Commit Time : 2022-03-11 17:54:37 +0000
> Build Time  : : 2022-03-11 17:58:39 +0000
> 
> Unlock key not found
> **********************************************
> *                                            *
> *   Please install a valid unlock key file   *
> *  You can do this by running the command..  *
> *                                            *
> *              tbutil unlock                 *
> *                                            *
> **********************************************
> 
> tbutil@tbutil-hotwarm-85df445bfb-nzqv6:~ $ </pre>

6. The `tbutil` binaries installed in the container require an "unlock key" file to be applied before they can be used. This is **not** a license (it confers no specific rights).

   In order to complete the installation, you will need to obtain a key. Please reach out to your Turbonomic field representative or support. They will supply you with a single line of text that includes your name or email address and the key string.

   **Note for Turbonomic employees**: You can obtain the required key when connected to the company VPN by browsing to https://tbutil.s3.eu-west-2.amazonaws.com/issue.html (this redirects to a private IP address so the redirect wont work without the VPN connection).

   Once you have the key, run the following command while logged in to the pod..

   - `tbutil unlock`

   Then copy-and-paste the entire key string (including the email address and key) into the putty window at the prompt "Enter key text:". Then press the return key. When using putty from a windows laptop (with default configuration), you can paste by clicking the right mouse button.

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
sh deploy-tbutil-{FLAVOUR}.sh -u
```

This deletes the deployment, pod and other elements but leaves the created PV in placed (if one was created). If you want to delete the PV as well then use a capital "-U" instead of lower case "-u", like this..

```
sh deploy-tbutil-{FLAVOUR}.sh -U
```

Note: some pod flavours do not support the capital-U option because they do not use a persistent volumne (PV).

If you installed using an earlier release, then run `kubectl delete -f FILENAME.yaml` for each of the .yaml files you used (or [yamlmaker](yamlmaker) created) at installation time. In this case, you need to delete the deployment BEFORE deleting the PV (if any).
