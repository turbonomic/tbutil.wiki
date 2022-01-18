# Installing TBUtil PODs

| Info | Value |
| ---- | ----- |
| Date | 18 Jan 2022 |
| Author | Chris Lowth - chris.lowth@turbonomic.com |
| TBUtil Version | 2.0m |

TBUtil is a command-line utility for accessing various features of Turbonomic/CWOM. It also includes a customised JavaScript 5 programming environment to allow users to develop custom scripts and reports.

TBUtil is available as a download for installation into Linux, Windows or MAC (Darwin) 64 bit platforms or as a set of pre-defined docker containers for installation into the "turbonomic" Kubernetes namespace.


## Container Flavours

***Note: In the following instructions, the string "{FLAVOUR}" should be replaced by the relevant flavour name (from the "Name" column of the table below).***

A number of flavours of TBUtil container are available. They are all based on the "Alpine" 3.13.4 container but include variations of TBUtil features as required, and so vary in size.

The following flavours are currently available:

| Name | Description |
| ------- | ----------- |
| base | A basic TBUtil installation with no plugins or other extended features. This forms the basis of all other flavours. |
| [actionscripts](K8S-ACTIONSCRIPTS) | This adds some skeleton action scripts (and an openssh server) to the base flavour. You can use this as the starting point for building your own real actions script integrations. |
| [chromedp](K8S-CHROMEDP) | An experimental TBUtil container with features that allow a headless Chrome browser to be controlled. This can be used to extract PNG images of Turbo UI widgets - etc. This is quite a big pod because it includes the "chromium" browser package. |
| [hotwarm](K8S-HOTWARM) | A TBUtil container with features for hot/warm standby backup of the Turbonomic system. |
| [flexera](K8S-FLEXERA) | A TButil container with features for extracting VM, Host and Cluster details into CSV files that can be imported into Flexera. |
| [healthcheck](K8S-HEALTHCHECK) | A TBUtil container with the features needed to generate a health-check document (for use by the Turbonomic field team). |
| full | All the above the features (except "healthcheck"), merged into a single container. Note: if you want to use the "chromedp" plugin, then you will need to add the "chromium" package to the pod. It is omitted from the standard pod in order to reduce its size. |


## Downloads

When the instructions that follow require a file to be downloaded, refer to the following table and click on the relevant link. You will not need all of these, so please read on and come back to this table to download the file that the instructions refer to.

Please note: `github` uses URL redirection for released files (such as those listed in the table below). This means that if you download using the `curl` Linux command, you need to use the options "-O" and "-L" (not just "-O") when downloading. For example:

```bash
curl -O -L https://...........
```

And **always** check the MD5 sum of any files downloaded before attempting to use them. You can do this by running the `md5sum` command and comparing the hex string it displays against the "Check Sum" column in the table below.

The Linux command for this is..

```base
md5sum FILE-NAME-GOES-HERE
```

<span style="color:  red">**NOTE:** If you get a "file not found" or equivalent error when donwloading any of these files, then (a) check that you are using the right URL but also (b) check that you are referring to the most recent release (we sometimes take the downloads for old releases down).</span>

| Flavour | Zip File | Check Sum |
| ------- | -------- | --------- |
| actionscripts | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-actionscripts-k8s-2.0m.zip) | <span style="color: orange">a1d843e260aab2efd8215fb94e03c81b</span> |
| base | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-base-k8s-2.0m.zip) | <span style="color: orange">a585d32d715472ba81a209ffbb618a13</span> |
| chromedp | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-chromedp-k8s-2.0m.zip) | <span style="color: orange">1fa06d2efca369850625fa3be5a7584c</span> |
| flexera | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-flexera-k8s-2.0m.zip) | <span style="color: orange">90d8089a94a23438d04d48b16c9d8018</span> |
| full | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-full-k8s-2.0m.zip) | <span style="color: orange">9d53e14f59a13ce41cef564427c3b5cb</span> |
| healthcheck | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-healthcheck-k8s-2.0m.zip) | <span style="color: orange">0db899e3fd1872f8fd242afa7e3770fb</span> |
| hotwarm | [click here](https://github.com/turbonomic/tbutil/releases/download/v2.0m/tbutil-hotwarm-k8s-2.0m.zip) | <span style="color: orange">4024c4488cb72d61f30eab69cc6e09d5</span> |


## Unlock key.

The `tbutil` binaries installed in the container require an "unlock key" file to be applied before they can be used. This is **not** a license (it confers no specific rights).

In order to complete the installation, you will need to obtain a key. Please reach out to your Turbonomic field representative or support. They will supply you with a single line text file that includes your name or email address and the key string. This will be needed during the installation process.

**Note for Turbonomic employees**: You can obtain the required key when connected to the company VPN by browsing to https://tbutil.s3.eu-west-2.amazonaws.com/issue.html (this redirects to a private IP address so the redirect wont work without the VPN connection).


## Off-Line installation.

Off-line installation is the process of deploying a TBUtil container POD into a Kubernetes environment that has no direct connection to the public (or private) docker hub. This will be the case on some Turbonomic OVA installations.

1. Download the container `tbutil-{FLAVOUR}-k8s-2.0m.zip` file by clicking on the relevant entry in the "Zip" column in the "Downloads" table above. This should download it onto your laptop/desktop system.

2. Copy the downloaded zip file into the `/tmp` directory on the Turbonomic OVA system using WinSCP (on Windows), scp or sftp (on Linux or MAC) or equivalent.

> For example (copying the 'hotwarm' zip file from a linux desktop)..
> <pre>
> [chris@song1 ]$ <b>scp tbutil-hotwarm-k8s-2.0m.zip turbo@10.11.19.111:/tmp</b>
> tbutil-hotwarm-k8s-2.0m.zip                 100%   16MB   2.1MB/s   00:08  </pre>

3. Log in to the Turbonomic system as user "turbo" using SSH (the popular free "putty" app is a good tool for this for windows users).

4. Unzip the file using the `unzip` command (or your equivalent). This will create some new files in the current directory.

> For example (unzipping the 'hotwarm' zip file)..
> <pre>
> [turbo@node1 ~]$ <b>cd /opt/turbonomic</b>
> [turbo@node1 ~]$ <b>unzip /tmp/tbutil-hotwarm-k8s-2.0m.zip </b>
> Archive:  tbutil-hotwarm-k8s-2.0m.zip
>   inflating: README.md               
>   inflating: tbutil-hotwarm-2.0m.tgz
>   inflating: yamlmaker  </pre>

5. Push the container image into the local docker using the commands:
    - `gunzip -v tbutil-{FLAVOUR}-2.0m.tgz`
    - `sudo docker image load -i tbutil-{FLAVOUR}-2.0m.tar`
    - `sudo docker images | fgrep tbutil-{FLAVOUR}`

> For example (loading and checking the 'hotwarm' image)..
> <pre>
> [turbo@node1 ~]$ <b>gunzip -v tbutil-hotwarm-2.0m.tgz </b>
> tbutil-hotwarm-2.0m.tgz:  58.8% -- replaced with tbutil-hotwarm-2.0m.tar
> 
> [turbo@node1 ~]$ <b>sudo docker image load -i tbutil-hotwarm-2.0m.tar </b>
> Loaded image: tbutil-hotwarm:2.0m
> 
> [turbo@node1 ~]$ <b>sudo docker images | fgrep tbutil-hotwarm </b>
> tbutil-hotwarm    2.0m       6d127268e6dd        2 minutes ago        41.7MB  </pre>


Now, jump to the steps listed in the section "Installing the K8S components", below. When running the "yamlmaker" tool you should select "no repository" in answer to the question "container image repository".


## On-Line installation

On-line installation is the process of deploying the latest TBUtil container POD into a Kubernetes environment that has direct connection to the public docker hub via the internet, or access to a private repository into which the container image has been loaded.

1. Download the `yamlmaker` tool into the `turbo` user's home directory on the OVA (or a location from which your local copy of the `kubectl` utility can be called to access your K8S cluster) using "`wget`", "`curl`" or equivalent. For example you could use one of..
   - `wget https://github.com/turbonomic/tbutil/releases/download/v2.0m/yamlmaker`
   - `curl -O -L https://github.com/turbonomic/tbutil/releases/download/v2.0m/yamlmaker`

2. Verify that the file downloaded correctly using the command below. Check that the message "`yamlmaker: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, stripped`" is displayed.
   - `file yamlmaker`

Now, continue with the steps listed in the section "Installing the K8S components", below.


## Installing the K8S components.

1. Run the `yamlmaker` tool (note: it will use your "kubectl" command to access the cluster).
   - `chmod +x yamlmaker`
   - `./yamlmaker`
   - The following questions will be asked..
     | Question    | Notes |
     | ----------- | ----- |
     | Pod Flavour | Press the space bar and select the flavour of pod you wish to install. |
     | TBUtil Pod Version | enter "2.0m" or other TbUtil version if you wish. |
     | Name space  | Press the space bar to select the name space. Selecting "turbonomic" will arrange for the POD to be installed in Turbonomic's home name space. If the namespace "tbutil" exists, you can select that as an alternative. |
     | Repository  | Press the space bar to select the repository to use. If you choose "other reachable repository", then you wil need to edit the generated yaml file to update it with the details. Choose "no repository" for an off-line installation. |
     | Timezone    | Enter a valid timezone. This must be have a value that is known to the [IANA Time zone database](https://www.iana.org/time-zones) as used in Alpine Linux. For example "Europe/London", or "GMT". |
   - You can use the following keys when using `yamlmaker`..
     | Key | Description |
     | --- | ----------- |
     | Tab or Down arrow | Move to next field |
     | Up arrow | Move to previous field |
     | Space | Open the selector list (if any) for the current field or select the highlighted selection. |
     | Enter | Open the selector list (if any) for the current field or select the highlighted selection or button. |
   - Select the "SAVE" when all questions have been answered.
   - This will create one or more yaml files, a shell script file and potentially display some warning messages (which you should read and take action on).

2. Review the created yaml files and make any required edits (including those mentioned in the warnings displayed by the tool). The files that are created will be listed against the message "`**** Written: `" displayed when the tool finishes. There are two possibilities, depending on your answers to the questions and the status of the K8S cluster..
   - `deploy-tbutil-{FLAVOUR}.yaml`
   - `pv-tbutil-{FLAVOUR}.yaml`

3. Run the created shell script file to apply the yaml files to the K8S cluster.
   - `sh deploy-tbutil-{FLAVOUR}.sh -i`

4. Check the status of the pod using the following command (where {NAMESPACE} should be replaced with "turbonomic" or "tbutil", depending on the answer you gave to the namespace question asked by `yamlmaker`).
   - `kubectl get pods -n {NAMESPACE}`

5. Open the bash shell in the pod using the commands:
   - `kubectl -n {NAMESPACE} exec -ti deploy/tbutil-{FLAVOUR} -- /bin/bash`
   - If that reports that the `deploy/..` syntax is not supported in your kubectl version, then use..
   - `pod=$(kubectl -n {NAMESPACE} get pods | awk '/tbutil-{FLAVOUR}/ {print $1}')`
   - `kubectl -n {NAMESPACE} exec -ti "$pod" -- /bin/bash`

> For example (for the 'hotwarm' flavour deployment)..
> <pre>
> [turbo@node1 ~]$ <b>pod=$(kubectl -n turbonomic get pods | awk '/tbutil-hotwarm/ {print $1}')</b>
> [turbo@node1 ~]$ <b>kubectl -n turbonomic exec -ti $pod -- /bin/bash</b>
> 
> TBUTIL: Unsupported Software, Copyright (C) Turbonomic 2018,2019,2020,2021
> GIT Tag     : 2.0a
> Commit Hash : fd883c00e0634c4b15b13df26b83d305d603e47f
> Commit Time : 2021-06-11 16:59:27 +0100
> Build Time  : 2021-06-14 09:43:49 +0100
> 
> **********************************************
> *                                            *
> *   Please install a valid unlock key file   *
> *                                            *
> **********************************************
> 
> tbutil@tbutil-hotwarm-85df445bfb-nzqv6:~ $ </pre>

6. Save the unlock key you obtained earlier into `/home/tbutil/.tbutilissue`. The web page will have given you some hints on how to apply the key it generated. Follow those instructions now. Then check that this has worked by running the following command..

   - `tbutil -V`

   This should show the tbutil version information, WITHOUT the "Please install a valid unlock key file" message.

> For example..
> <pre>
> tbutil@tbutil-hotwarm-85df445bfb-nzqv6:~ $ <b>read -p "Key: " key</b>
> Key: <b>mickey.mouse@mail.example.com:$2a$10$RPY3izDOuj2akTA7..Jox/r3LBCAuyrS/3Zgd1PLbQggQ</b>
> 
> tbutil@tbutil-hotwarm-85df445bfb-nzqv6:~ $ <b>echo "$key" > /home/tbutil/.tbutilissue</b>
>
> tbutil@tbutil-hotwarm-85df445bfb-nzqv6:~ $ <b>tbutil -V</b>
> TBUTIL: Unsupported Software, Copyright (C) Turbonomic 2018,2019,2020,2021
> Issued To   : mickey.mouse@mail.example.com
> GIT Tag     : 2.0m
> Commit Hash : fd883c00e0634c4b15b13df26b83d305d603e47f
> Commit Time : 2021-05-05 12:14:47 +0100
> Build Time  : 2021-05-05 12:16:14 +0100
> API Version : 6.4.35 </pre>

Now you are ready to run through the flavour-specific set up steps (click on the relevant link in the left-hand column of the "container flavours" table at the top of this page for more details).


## Uninstalling.

Please refer to the pod-specific documentation for any steps required before uninstalling the pod itself. Once you have performed the suggested steps (if any) then you can either uninstall the pod completely, or just scale the relevant K8S deployment down to zero replicas (which will allow you to scale it back up to one if desired, later).


### Scaling the deployment to zero replicas.

Run the command..

```
kubectl -n {NAMESPACE} scale deploy tbutil-{FLAVOUR} --replicas=0
```

Where "{NAMESPACE}" should either be "turbonomic" or "tbutil" depending on how you originally installed it.


### Deleting the K8S resources.

If you installed using the 2.0m (or later) release of the tbutil pod, then run the command ...

```
sh deploy-tbutil-{FLAVOUR}.sh -u
```

This deletes the deployment, pod and other elements but leaves the created PV in placed (if one was created). If you want to delete the PV as well then use a capital "-U" instead of lower case "-u", like this..

```
sh deploy-tbutil-{FLAVOUR}.sh -U
```

If you installed using an earlier release, then run `kubectl delete -f FILENAME.yaml` for each of the .yaml files you used (or yamlmaker created) at installation time. In this case, you need to delete the deployment BEFORE deleting the PV (if any).
