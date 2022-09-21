NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# TBUtil 3.0d - yamlmaker

*Last updated: 26 Aug 2022*

The "yamlmaker" tool creates the yaml files needed to deploy one of the TbUtil K8S pods, along with a shell script to apply them and make any other changes required.

It works by inspecting the existing K8S configuration and combining this with the requirements of the different pod types.

## Usage

Usage is:

```
	yamlmaker [options]
```

Where:

| Option | Description |
| ------ | ----------- |
| -a     | Ask all possible questions (even about things that are normally gleaned from the cluster automatically). |
| -n     | Dont display the UI but use values gleaned by interrogating the Kubernetes cluster and optionally overridden using environment vars. |
| -N     | Dont display the UI but use only the default answers to all questions (dont interrogate the Kubernetes cluster). Optionally override some values using environment vars. |
| -P     | Allow the user to select pre-release / developer use cases (see the "FLAVOUR" section, below). |
| -k {prog} | The name (or path) of the program to use in place of kubectl (eg: 'oc'). The command must understand some base kubectl subcommands. If a login is needed to access your cluser, then you should do that BEFORE running yamlmaker. |
| -e {n=v} | Set environment variable 'n' to value 'v' |
| -p {name} | Specify the pod name to use in place of the auto-generated one. |

(Note: -a, -n and -N cannot be used together)

## Environment variables

The parameters you enter via the tool's form can be supplied in environment variables. If you specify the "-n" or "-N" option when running the tool, the interactive screen will be skipped and the default/env-var values will be used.

Note: environment variables are not used if you dont specify "-n" or "-N".


### FLAVOUR

| Value | Description | Developer Pod? |
| ----- | ----------- | -------------- |
| actionscripts | Action Scripts | Y |
| arango | Experimental ArangoDB export | Y |
| adoption | Adoption Review | - |
| base | Base (mimimal) | Y |
| chromedp | Chrome DP | Y |
| flexera | Flexera integration (deprecated) | Y |
| full | Full (all features in one) | Y |
| hotwarm | Hot/Warm Backup | - |
| reportmailer | Extract and mail PDF reports and CSV tables from Turbo's embedded reporting system. | - |

The flavours marked as "Dev Pod" are normally hidden from the yamlmaker user interface. You need to specified the option "-P" to allow them to be selected.


### NAMESPACE

| Value | Description |
| ----- | ----------- |
| turbonomic | turbonomic - The Turbonomic application namespace |
| tbutil | tbutil     - A namespace dedicated to TBUtil PODs |


### SOURCE

| Value | Description |
| ----- | ----------- |
| dockerHub | Public Docker Hub (internet access available) |
| privateRepos | Private Repository (you will need to edit the yaml) |
| offLine | No Reachable Repository (off-line deployment) |
| labRepos | Turbonomic's in-house Lab Repository |


### TIMEZONE

Valid examples:

- Etc/GMT
- Etc/GMT+4
- Etc/GMT-2
- America/New_York
- Europe/London
- US/Central


### VERSION

The version of tbutil being deployed.

If uses a combination of numbers and letters, like this: "3.0d".
