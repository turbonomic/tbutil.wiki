NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# TBUtil 3.0d Quick Install Guide.

*Last updated: 22 Aug 2022*

## Installing from downloaded zip file.

**(For case where you are not using a pre-packaged Kubenetes POD)**

[Click here to download the correct zip file for your platform](ZIP-DOWNLOAD).

Once downloaded, un-zip the file into a directory of your choice. For example (for version 3.0d, Linux)...

```
$ cd $HOME
$ unzip $HOME/Downloads/tbutil-3_0d-linux.zip    (or the location you have copied the zip file to)
```

Now "cd" into the directory that you unzipped into and run the "install.sh" or "install.bat" script from there. For example (on Linux) ...

```
$ cd tbutil-3_0d
$ sh install.sh
```

You will be asked to select the target directory for the intallation.

In Linux and MAC, the directory can be one of:

| Option | Directory | Comment |
| ------ | --------- | --------|
| 1 | $HOME/bin | if tbutil is only to be used by a singe user |
| 2 | /usr/local/bin | if you want all users to be able to access the same copy of the tool (you'll need to have root access to set this up) |
| 3 | /opt/local/bin | on a Turbonomic instance, where you want all users to be able to access the tool (you'll need to have root access to set this up) |
| 4 | Somewhere else | if you want to keep tbutil, tbscript, etc somewhere else |

In Windows, the directory could be:

| Option | Directory | Comment |
| ------ | --------- | --------|
| 1 | %USERPROFILE%\tbutil | if tbutil is only to be used by a singe user |
| 2 | %USERPROFILE%\Desktop\tbutil | if tbutil is only to be used by a singe user (alternative location) |
| 3 | %ProgramFiles%\Turbonomic\tbutil | if you want all users to be able to access the same copy of the tool (you'll need to have administrator access to set this up) |
| 4 | Somewhere else | if you want to keep tbutil, tbscript, etc somewhere else |

If this is a new installation of TButil (rather than being an upgrade of an existing installation) you should configure an unlock key and credentials for your default Turbonomic instance by following the steps in the sections "Obtain the unlock key" and "Setting up credentials and testing", below.

## Non-interactive installation.

If you need to install using a script rather than by answering questions interactively, this can be achieved by setting a number of environment variables prior to running install.sh or install.bat. The variables that can be used for this purpose are..

- `TARGET_DIRECTORY_NUMBER` = 1, 2, 3 or 4 (defaults to 4 if `TARGET_DIRECTORY_PATH` is set)
- `TARGET_DIRECTORY_PATH` = full path name (not relevant if number 1, 2 or 3 selected)
- `CREATE_DIRECTORY` = y or n (defaults to 'y' if `TARGET_DIRECTORY_NUMBER` is 4)
- `DELETE_EXISTING` = y or n (defaults to 'y' if `TARGET_DIRECTORY_NUMBER` is 4)

It is normally enough just to set the `TARGET_DIRECTORY_PATH` - this setting drives defaults for the other three variables.




## Obtain and apply the unlock key.

The `tbutil` binaries installed in the container require an "unlock key" file to be applied before they can be used. This is **not** a license (it confers no specific rights).

In order to complete the installation, you will need to obtain a key. Please reach out to your Turbonomic field representative or support. They will supply you with a single line text file that includes your name or email address and the key string. To apply the key, run the following command and enter the key when you are prompted for it..

```
tbutil unlock
```


**Note for Turbonomic employees**: You can obtain the required key when connected to the company VPN by browsing to https://tbutil.s3.eu-west-2.amazonaws.com/issue.html (this redirects to a private IP address so the redirect will fail work without a VPN connection).


## Setting up credentials and testing

(refer to the IWO.pdf document instead for information about configuring IWO instance credentials).

Configure credentials. Eg: answer the questions asked by ...

```
tbutil save credentials
```

If you want to access the MySQL database remotely, then you will also need to run..

```
$ tbutil save ssh credentials (not needed if running on the instance itself)
$ tbutil save db credentials
```

Alternatively: to set all credentials at once, run the command..

```
$ tbutil save all credentials
```

You can test these settings by running the command..

```
$ tbutil ping -sql
```

If you are going to use tbutil or tbscript on a Turbonomic V6 instance to run in action scripts then you also need to create credentials for the "tomcat" user..

```
$ su -l tomcat -s /bin/bash
$ tbutil save credentials
$ tbutil ping
$ tbutil save db credentials
$ tbutil ping -sql
$ exit
```

If you are going to access more than one Turbonomic instance there are several options you can use. See README.pdf for all the details.
