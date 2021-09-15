# TButil 2.0j - Turbonomic Command-Line Utility

*Last updated: 14 Sep 2021*

## Introduction

"tbutil" is a swiss-army-knife command line utility for accessing a running Turbonomic instance using the REST API (and other access methods). The utility provides a number of low and high level function abstractions, the full list of which can be displayed by running "tbutil" with no command line arguments.

64-bit executable binaries are available for the Linux, MAC (aka "Darwin") and Windows operating systems.

The tool is written in the Golang and JavaScript languages and makes extensive use of the Turbnomic GoLang API client library (turbo-api-client-lib).

TButil includes an embedded JavaScript engine that can be used to format the output of queries or drive the API directly. A slightly extended instance of the pure-go "[OTTO](Otto)" JavaScript engine is used for this purpose. Note: "[OTTO](Otto)" is *not* "NODEJS", and attention has been paid to keeping the use of JS scripts as simple as possible (there is no need to wrestle with the complexities asynchronous I/O or promises).


## Deploy in a pre-packaged Kubernetes Pod.

A number of pre-packaged TbUtil pod flavours are available for use. At the time of writing, these include...

* Base Pod (TbUtil with no additional features or plugins).
* [Action Script foundation](K8S-ACTIONSCRIPTS).
* [ChromeDP](K8S-CHROMEDP) - take UI screen shots from the command shell.
* [Flexera Integration](K8S-FLEXERA).
* [Hot-Warm backup](K8S-HOTWARM).
* Full Pod (all feature pods combined into one).

Other related pages:

* [Pod installation instructions](K8S-INSTALL)
* [Internals of the TbUtil Pods](K8S-INTERNALS)


## Download and Install pre-compiled binaries.

[Click here](ZIP-DOWNLOAD) to download binaries for OVA or Laptop installation.

Once you've downloaded the relevant ZIP, follow the instructions contained in [QUICK-INSTALL](QUICK-INSTALL). This takes you through the process step by step.


## Scripted non-interactive installation.

(This information is also held in the [QUICK-INSTALL](QUICK-INSTALL) guide).

If you need to install using a script rather than by answering questions interactively, this can be achieved by setting a number of environment variables prior to running install.sh or install.bat. The variables that can be used for this purpose are..

- `TARGET_DIRECTORY_NUMBER` = 1, 2, 3 or 4 (defaults to 4 if `TARGET_DIRECTORY_PATH` is set)
- `TARGET_DIRECTORY_PATH` = full path name (not relevant if number 1, 2 or 3 selected)
- `CREATE_DIRECTORY` = y or n (defaults to 'y' if `TARGET_DIRECTORY_NUMBER` is 4)
- `DELETE_EXISTING` = y or n (defaults to 'y' if `TARGET_DIRECTORY_NUMBER` is 4)

It is normally enough just to set the `TARGET_DIRECTORY_PATH` - this setting drives defaults for the other three variables.


## Configuring credentials

TbUtil (and TbScript) need to know the login credentials required to access the Turbonomic API (and other services of interest).

These can be passed to the utility in a number of ways..

* As an optionally shortened URL, given in the first parameter of the command line when running "tbutil".
  * Eg: `tbutil administrator:adminPassword%21@turbo.home.com list groups -l`
* A URL passed in the environment variable "TURBO_CREDENTIALS".
* You can save the details in the file $HOME/.tbutilrc file (using the "tbutil save credentials" command) and refer to the block name (with a leading "@") as the first argument on the command line when running "tbutil" etc.
  * Eg: `tbutil @turbo01 list groups -l`
* If you save the credentials as the default block then you can omit any credentials reference from the command line entirely.
  * Eg: `tbutil list groups -l`
* You can refer to a saved credential block using the "TURBO_CREDENTIALS" env var.

See [Credentials](Credentials) for full details.


## Command line conventions

The tool implements a number of actions which are identified by multi-word sub-commands, for example: "list groups", "export dynamic group", etc. The wording of these sub-commands is designed to be moderately self-explanatory.

You can see the full list of available commands by running..

```bash
tbutil help all
```

Many of these sub commands take an optional flag that describes how to format the output. These are common to many commands and have the same meaning in all contexts.

The "list" commands typically list the relevant entity UUIDs when no flags are specified but you can use the "-l" option to get more detail.

Where a command requires textual input (for example: some of the "import" commands), tbutil may take it from the standard input. So if you run one of these without an input redirection, the command can silently appear to hang (but it is actully waiting for input).

The tool is not intended to expose ALL the available Turbonomi API calls via mnemonic commands - just a subset that has been identified over time as useful to the EMEA CS group. However you can use the "get", "delete", "put" and "post" commands to access the missing API functions if you know the URI, query parameters and body content conventions. The swagger documentation is your friend here.

Many of the implemented sub-commands support a number of common option flags ([listed here](common-options)).

It is the intention of the author to arrange for the tool to support all format flags on all relevant sub commands in due course. A subset of these combinations is currently avaiable - as documented in the help text that you can view by running `tbutil help all`.

Following the flag, any arguments required by the command are specified.

So, consider the following command line ..

```
$ tbutil list actions -x actions.xlsx Market
```

The requested sub command is "list actions" - which (you'd probably guessed) lists the actions for an entity who's UUID is given.

In this example, the entitiy UUID is the string "Market".

The "-x" flag above tells the program to write it's output to the Excel workbook "actions.xlsx".

Note that placing the options immediately after the sub command words is important. So, by way of example, the following will NOT work...

```bash
$ tbutil list actions Market -x actions.xlsx
$ tbutil -x actions.xlsx last actions Market
.. etc ..
```


## JavaScript formatters.

Commands that support the "-s" option can format their output using a simple custom JS script. This mechanism is [described here](formatter-scripts).


## TBScript

The tool can also run a pure JS script without the results of a pre-defined query being passed, but with direct access to the full set of Turbonomic API functions. The command line looks like this ...

```
$ tbutil -s scriptfile.js argument argument2 .. 
```

If the "tbutil" binary is soft or hard-linked as "tbscript", you can also use the alternative command line:

```
$ tbscript scriptfile.js argument argument2 .. 
```

On Linux and Darwin systems, if the script file starts with the line "#! /usr/bin/env tbscript" AND is in the path AND has execute permission, you can call it directly by name:

```
$ scriptfile.js argument argument2 .. 
```

If you need to specifiy credentials on the command line in this latter case you have to use the "-c" flag, like this...

```
$ scriptfile.js -c @demo arg1 arg2 ...
```

Scripts run in this way have access to a number of additional built-in functions and objects that are not available to JS formatter scripts. See [JS-ADDINS](JS-ADDINS) for details.

The script uses the connected "client" object to make all the API calls directly in JS code. For example, this script finds and lists the UUID and name of all entities of a specified class (this example can be found in the "examples" folder)..

```
#! /usr/bin/env tbscript

if (args.length != 1) {
  print("Usage is: findEntities.js {entityClass}")
  return 2
}

var opts = {
  q: "",
  types: args[0]
}
rtn = client.getSearchResults(opts)

var headers = [ "UUID", "Name "]
var rows = [ ]
for (var i = 0; i < rtn.length; i +=1) {
  rows.push([rtn[i].uuid, rtn[i].displayName])
}

if (rows.length == 0) {
  println("** No entities found **")
  return 1;
} else {
  rows.sort(function (a,b) {
    if (a[1] > b[1]) return 1
    if (a[1] < b[1]) return -1
    return 0
  })
  printTable(headers, rows)
  return 0;
}
```

### JS Language syntax extensions.

The "[Otto](Otto)" interpreter used by tbutil/tbscript is EcmaScript 5 compatible but we have added limited support for a handful of nice ES6 features too, these are..

* Template strings
* Fat Arrow functions
* Optional chaining

See [JsExtensions](JsExtensions) for details.


### Error handling

Errors returned by Turbonomic in response to API requests made by the tool result in exceptions being thrown by the `client` API functions. You can catch these using JavaScript's try/catch syntax. You can also obtain details of the error body (if it was in a JSON format) using `client.lastException()`. This typically returns an object with two or three fields (type [integer], exception [string] and optionally: message [string]).

```
try {
  var opts = {
    q: "",
    types: args[0]
  }
  var rtn = client.getSearchResults(opts)
} catch (err) {
  eprintln("ERROR : "+err);
  eprintln(client.lastException().message)
}
```

## Usage Examples

### Get usage help

Just run "tbutil" with no arguments.

```text
TBUTIL: Unsupported Software, Copyright (C) Turbonomic 2018,2019,2020,2021
Issued To   : chris.lowth@turbonomic.com
GIT Tag     : 2.0j
Commit Hash : e10ed30311d502e49f5cd5f4ed6f4f4640249d5f
Commit Time : 2021-09-15 14:09:04 +0100
Build Time  : 2021-09-15 14:09:46 +0100
(use "tbutil -version" for more version info)

Usage:
  tbutil [{cred}] [32maccept[0m|[32mreject[0m [32maction[0m {action_uuid}
  tbutil [{cred}] [32mcreate[0m|[32mdelete[0m|[32mexport[0m|[32mimport[0m|[32mlist[0m|[32mlint[0m|[32mlogging[0m|[32mprint[0m|[32mpsql[0m|[32mreset[0m|[32mscreenshot[0m [[36m-help[0m] ...
  tbutil [{cred}] [32mdelete[0m|[32mpost[0m|[32mput[0m [[36m-j[0m|[36m-s ..[0m|[36m-y[0m] [[36m-jsfilter ..[0m] {path} < {json_body_file}
  tbutil [{cred}] [32mget swagger[0m
  tbutil [{cred}] [32mget[0m [[36manon[0m] [[36m-j[0m|[36m-s ..[0m|[36m-y[0m] [[36m-jsfilter ..[0m] {path}
  tbutil [{cred}] [32mping[0m [[36m-sql[0m|[36m-ssh[0m|[36m-isXL[0m|[36m-isIWO[0m]
  tbutil [{cred}] [32mrediscover[0m|[32mvalidate[0m [32mtarget[0m [[36m-by-name[0m] {target_id_or_name} ...
  tbutil [{cred}] [32mshell[0m {arguments} ...
  tbutil [{cred}] [32msql[0m [[36m-help[0m|[36m-test[0m] [[36m-j[0m|[36m-s ..[0m|[36m-y[0m|[36m-x ..[0m] [[36m-columns ..[0m] [[36m-o {csv_file}[0m] {sql_file} [{arg} ...]
  tbutil [{cred}] [32mwhat[0m [[36m-help[0m] {method} {url}
  tbutil [32mcrypt[0m [ [36m-create-key[0m | [36m-delete-key[0m | [36m-target[0m {file} | [36m-user[0m {file} | [36m-proxy[0m {file} | [36m-encode[0m [{clear_text}] ]
  tbutil [32mhelp[0m [{keyword}|[36mall[0m|[36menv_vars[0m|[36mfunctions[0m]
  tbutil [32mopensource licenses[0m

  tbutil [{cred}] [32m-s[0m|[32mscript[0m [[36m-p[0m] {js-file-name} [[36m{arguments} ...[0m]

Options:
  -by-name    : the item is specified by display name rather than uuid
  -columns    : list of column numbers to show (comma delimited, starting at 0)
  -create-key : create the encryption key file
  -delete-key : delete the encryption key file
  -encode     : display the encoded version of the clear text
  -help       : display help about the sub command (only those with the option shown)
  -isIWO      : print 'true' if the instance is IWO, or 'false' otherwise
  -isXL       : print 'true' if the instance is running Turbonomic XL, or 'false' if classic
  -j          : output to stdout in JSON format (use capital -J to exclude indentation spaces)
  -jsfilter   : use the specified JS script or expression to filter the rows displayed
  -o          : write output to the CSV file directly
  -proxy      : edit a 'http proxy' export file
  -s          : output to stdout using the specified JS script
  -sql        : test the connection with the MySQL service
  -ssh        : test the connection with the SSH service
  -target     : edit a 'target' export file
  -test       : test the connection
  -user       : edit a 'user' export file
  -x          : output to the specified xlsx, csv, lst, txt or html file
  -y          : output to stdout in YAML format

The optional '{cred}' argument provides the credentials for the connection with Turbonomic. It may be..
* A URL in the format: [PROTOCOL://]USER:PASS@HOST[:PORT][/PATH]
* "@" followed by a name: credentials taken from the named block in .tbutilrc (see "save credentials").
* Absent, in which case the TURBO_CREDENTIALS environment variable will be used if defined.
* Absent but no TURBO_CREDENTIALS defined: the "@default" block from .tbutilrc is used.

Download code and docs from:
   https://github.com/turbonomic/tbutil/wiki
```

### Get the list of clusters

```
$ tbutil list clusters -l
UUID                                                        Class    Name                                               Environment  Severity  
----------------------------------------------------        -------  -------------------------------------------------  -----------  --------  
vcvmt.demo.vmturbo.com-ClusterComputeResource-domain-c83    Cluster  HawthorneCloud\Production                          ONPREM       Major     
vcenter.demo.vmturbo.com-ClusterComputeResource-domain-c26  Cluster  HawthorneSales\Turbonomic SE Lab                   ONPREM       Major     
99408929-82cf-4dc7-a532-9d998063fa95                        Cluster  RedHatDC-NFS\RedHatDC-NFS\RedHatCluster-NFS        ONPREM       Minor     
77b4dd1f-573a-4bab-b5cc-23f023e0bbcb                        Cluster  RedHatDC-NFS\RedHatDC-NFS\RedHatCluster2-NFS       ONPREM       Normal    
0e0501b6-797a-4058-93bf-f7119433a756                        Cluster  RedHatDC-iSCSI\RedHatDC-iSCSI\RedHatCluster-iSCSI  ONPREM       Normal    
```

### List templates

To get a summarized list of templates on stdout..

```
$ tbutil list templates -l
```

To get a fuller extract into an multi-sheet Excel workbook that includes all the parameters configured for each template.

```
$ tbutil list templates -x templates.xlsx
```

Or similarly, to a csv file:

```
$ tbutil list templates -x templates.csv
```

## Turbonomic database access.

See the sql-plugin documentation for more info.


## Configuration Export and Import

A growing number of configuration features can be exported from Turbonomic instances and imported back using tbutil.

There are "export" and "import" subcommands in tbutil for these features, and these all work the same way.

It is the author's intent to cover all Turbonomic configuration object types in due course. To identify those that are currently supported run..

```
tbutil help import
tbutil help export
```

### Exporting

The "export" commands perform the required API calls to extract the details of a configuration element identified by a key (uuid or name) and write the information to stdout in a JSON format. The output is NOT an exact duplicate of the data returned by the API call(s) used but is simplified to be human readable, and importable using the matching "import" command. The resulting file has some fields (such as UUIDs) stripped from it and others combined or simplified. The resulting file does not include secrets (such as passwords) - see below for instructions on handling these).

The export sub commands all support the formatting options of "-j", "-y" and "-s" which allow the actual raw API body to be presented as desired. If the "export" command is run without any of these options, the output is formatted for use by the matching "import" command (this is the normal use case).

The export subcommand usage is..

```
tbutil [credentials] export {configuration_type} [-j|-y|-s {script_name}] {uuid} > {json_output_file}
```

Example: first find the UUID of the configuration object (using list -l) and then export it, like this..

```
tbutil @demo2 list templates -l

# Select the UUID for the template of interest from those just listed and use in the "export" command...

tbutil @demo2 export template _wIBz8Jj4EeC6nYMiQT1jqA > template1.json
```

### Importing

Once you have the exported file, you can edit it and import it back into the same (or another) Turbonomic instance, like this ...

```
tbutil @chris_demo import template template1.json
```

If the "-edit" option is specified on the "import" command line, then the configuration must already exist and the new configuration details will replace the existing ones.

If the "-create" option is specified, then the configuration item MUST be new (an error will be thrown if it already exists).

If neither "-edit" nor "-create" are specified then the command either creates or edits the configuration as appropriate.

### A note about scopes

If the configuration refers to a scope (eg: one or more groups) then the "import" command searches for those scopes by name and updates their details to include the relevant UUIDs. In these cases it is an error for the scrope group NOT to exist in the target Turbonomic instance, or for more than one group to exist with the specified name.

### Handling secrets

If the configuration object has secret information (like passwords) associated with it, the Turbonomic API does not return them in the payload of the "export" APIs. This is a very reasonable limitation to accept for obvious security reasons.

In these cases, the "export" function provides a field in the output who's name starts with a dollar symbol and who's value is an empty string. Before importing the resulting file you must add the password to the file in encrypted form. A file with blank secrets cannot be imported.

The interactive "tbutil crypt" tool is provided for this purpose. When you run it without further parameters, the command presents a simple text menu. The options of which are..

| Option | Description |
| ------ | ----------- |
| q | Quit the utility |
| c | Create an encryption key file in $HOME/.tbutilkey. This MUST exist before passwords can be encrypted and written to the JSON configuration files. |
| d | Delete the encryption key file if it exists (you will be asked for confirmation first). |
| t | Insert an encrypted password (and, optionally, other target-specific secrets) into a "target" configuration export file. |
| u | Insert an encrypted password into a "user" configuration export file. |

### Example walk-through

Here's an example showing how to export a target from the system who's credentials are stored against the key "@demo3", add a password to the file and import the target to the instance with credentials "@other_turbo".

First: if the credentials for "@demo3" have not yet been defined then you'll need to run...

```
$ tbutil @demo3 save credentials
  (answer the questions it asks)
```

Then find the target of interest, make a note of its UUID and use that to export it...

```
$ tbutil @demo3 list targets -l
$ tbutil @demo3 export target _PXzKoGgkEeiMLvmQukui5A > target.json
```

This is what the resulting file looks like. Note the empty "$encrypted" field in the "Password" bock.

```
$ cat target.json
{
    "category": "Hypervisor",
    "displayName": "rhevm.demo.vmturbo.com",
    "inputFields": [
        {
            "displayName": "Address",
            "name": "address",
            "value": "rhevm.demo.vmturbo.com"
        },
        {
            "displayName": "Username",
            "name": "username",
            "value": "admin"
        },
        {
            "$encrypted": "",
            "displayName": "Password",
            "name": "password"
        }
    ],
    "type": "Red Hat Virtualization Manager"
}
```

Before you can import this file into an instance you need add the encrypted password to the file.

And before you can do THAT you need to ensure the encryption key has been created on your local system. If you have already created the key on another system or as another user, just copy the ".tbutilkey" file into your home directory. But if you haven't got a key file already, then run the "c" menu option of "tbutil crypt", like this ...

```
$ tbutil crypt
=======================================================================
Key file = '/home/chris/.tbutilkey'
=======================================================================
c: create key file
d: delete key file
t: add password to 'target' json file
u: add password to 'user' json file
q: quit
>> c

Created /home/chris/.tbutilkey

=======================================================================
Key file = '/home/chris/.tbutilkey'
=======================================================================
c: create key file
d: delete key file
t: add password to 'target' json file
u: add password to 'user' json file
q: quit
>> q
```

Now you are ready to add the password to the export file using either the "t" menu choice or the "-target" command line switch of "tbutil crypt". For example...

```
$ tbutil crypt -target target.json 
Password: 
```

Note that you'd use the "-user" option in place of "-target" if you're adding a password to a user export file.

Also note that the password is hidden as you type it (except on cygwin).

You can now import the target into another Turbonimic instance. If the system you are going to run the "import" command on is different from the one you performed the above steps on then you need to copy "$HOME/.tbutilkey" and the export files over. Once that has been done, you can run the import command...

```
$ tbutil @other_turbo import target target.json
```

The UUID of the newly created target will be displayed if the command runs successfully.

### Example: script to change target's password.

The following shell script could be used as the foundation of a script to change the password for a target.

The following variables must be pre-set.

| Variable | Description |
| -------- | ----------- |
| CREDENTIALKEY | The tbutil credential key |
| TARGETNAME | The name of the target |
| PASSWORD | The new password |

Note: this assumes that the .tbutilkey file already exists.

```
CREDENTIALKEY=turbonomic-credential-key-here
TARGETNAME=vcenter-hostname-here
PASSWORD=secret-password-here

# Step 1 - map a target name to it's UUUID
UUID=$(tbutil @$CREDENTIALKEY list targets -j -jsfilter '($.displayName=="'$TARGETNAME'")' | jq -r '.[].uuid')

if [ "$UUID" = "" ]; then
	echo UUID not found
	exit 2
fi

# Step 2 - export the existing target configuration
tbutil @$CREDENTIALKEY export target $UUID > /tmp/target$$.json || exit 2

# Step 3 - patch the password into the file
echo "$PASSWORD" | tbutil crypt -target /tmp/target$$.json || exit 2

# Step 4 - apply the updated target configuration
tbutil @$CREDENTIALKEY import target -edit /tmp/target$$.json || exit 2

# Step 5 - clean up the temporary file
rm /tmp/target$$.json
```

NB: The above should not be considered "production worthy" but is supplied as an example. It does not (for example) do thorough error checking.

## Environment variables

Tbutil understands and uses a number of environment variables. You can obtain a list of these with a brief description of each by running the command:

```
tbutil help env-vars
```

Please also see the "non-interactive installation" and "non-interactive credential storage" sections above for info about some additional variables not listed in *this* section.

They can be set in the normal way using the client system's mechanisms, OR by using "magic comments" in the script code.

The most popular way of setting temporary env vars in systems that use the BASH shell is to specify them immediately before the command, like this ...

```
TURBO_CREDENTIALS=@demo tbutil list groups -l
```

You can do this using the "env" program too ...

```
env TURBO_CREDENTIALS=@demo tbutil list groups -l
```

If you want the variable to be set longer term, then use the "export" command ...

```
export TURBO_CREDENTIALS=@demo
tbutil list groups -l
```

Or you can added specially formatted comments to your JavaScript code, like this ...

```
 // :setenv: TURBO_CREDENTIALS=@demo
 // :setenv: TURBO_JS_DEBUG=on
```

or by using the JavaScript function `setenv()`, like this..

```
setenv("TURBO_CREDENTIALS", "@demo");
setenv("TURBO_JS_DEBUG", "on");
```

## Files

The tbutil suite of programs use a number of files to hold credential and other security-released information. These are described below.

On Linux, these are all stored in the user's home directory (unless otherwise indicated in environment variables). On windows, they are stored in the user's profile directory.

### .tbutilrc

This is a JSON file that holds all the configured credentials that are saved using "save credentials" and are referenced using key names starting with "@". The file contains the IP address of the instance and the usernames and passwords needed to access the API and optionally SSH and MySQL DB.

The file path can be overridden by setting the TURBO_CREDENTIALS_FILE environment variable.

### .tbutilcookies

This directory is where the HTTP cookies are cached for the REST API calls.

### .tbutilkey

The file that holds the encryption key used and managed by the "tbutil crypt" command. See also the TURBO_CRYPTO_KEY_FILE env var.

### .ssh/id_rsa

The file that (by default) holds the ssh certificate for certificated connections.
