NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Configuration Export and Import

A growing number of configuration features can be exported from Turbonomic instances and imported back using tbutil.

There are "export" and "import" subcommands in tbutil for these features, and these all work the same way.

It is the author's intent to cover all Turbonomic configuration object types in due course. To identify those that are currently supported run..

```
tbutil help import
tbutil help export
```

## Exporting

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

## Importing

Once you have the exported file, you can edit it and import it back into the same (or another) Turbonomic instance, like this ...

```
tbutil @chris_demo import template template1.json
```

If the "-edit" option is specified on the "import" command line, then the configuration must already exist and the new configuration details will replace the existing ones.

If the "-create" option is specified, then the configuration item MUST be new (an error will be thrown if it already exists).

If neither "-edit" nor "-create" are specified then the command either creates or edits the configuration as appropriate.

## A note about scopes

If the configuration refers to a scope (eg: one or more groups) then the "import" command searches for those scopes by name and updates their details to include the relevant UUIDs. In these cases it is an error for the scrope group NOT to exist in the target Turbonomic instance, or for more than one group to exist with the specified name.

## Handling secrets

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

## Example walk-through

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

## Example: script to change target's password.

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
