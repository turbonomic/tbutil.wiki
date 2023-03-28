## Credentials

Note 1: the approach for configuring credentials for IWO is described in the [IWO](IWO) document. What follows refers to Turbonomic and CWOM variants only.

Note 2: After reading this page, refer to [SSO](SSO) if your Turbonomic instance uses SSO/SAML authentication.


Before using "tbutil" you need to determine the API user name, password and IP address or hostname of the Turbonomic VM and an optional port number (if not the default).

These can be passed to the utility in one of four ways..

* As a URL, in the first parameter of the command line when running "tbutil".
* As a URL in the environment variable "TURBO_CREDENTIALS".
* Saved in the file $HOME/.tbutilrc (or the file named in the TURBO_CREDENTIALS_FILE environment variable) by the "tbutil save credentials" command (DONT edit this file by hand).
* As a reference to a saved credemtial block, named in the "TURBO_CREDENTIALS" env var.

The third or fourth approaches are the recommended ones.

If one of the first two options is used, the credentials should be combined into a single string, the shortest form of which looks like..

```
username:password@host
```

Note: if the username or password include any special characters (such as "/", ":", "%", "+" or "@") that are part of the URL syntax, then these should be escaped using a "%" followed by the two hex digits that represent the character. For example: use "%21" to encode an exclamation mark (you dont need to worry about this issue when using "save credentials").

The fuller format follows the URL syntax standard, but *must* include the basic authentication fields ...

```
[protocol://]username:password@host[:port][/base_path]
```

Here again: special characters must be escaped.

If the credentials are to be saved into the .tbutilrc file (or equivalent) then the subcommand "save credentials" should be used to do this in order to save the password in an encrypted form. When answering the questions, you should NOT escape special characters - that will be done automatically for you.

In this case, sets of credentials are saved in the file against key strings (which can be the turbo instance host name or anything else). The key is specified following a "@" as the first parameter of the tbutil command line when saving or using credentials.

For example:

```
$ tbutil @demo1 save credentials
... answer the questions asked
$ tbutil @demo1 list markets -l
```

If the first argument is neither a "@name" or a URL and the TURBO_CREDENTIALS environment variable is not set, then the tool attempts to use the "default" block in the .tbutilrc file. This means that these two commands are equivalent..

```
$ tbutil list markets -l
$ tbutil @default list markets -l
```

The fields of the credentials are...

| Component | Description                                                                      |
| --------- | -------------------------------------------------------------------------------- |
| protocol  | either "http" or "https". The default is "https".                                |
| username  | (mandatory) the API access user name or "?".                                     |
| password  | (mandatory) the password to use or "?".                                          |
| host      | (mandatory) the IP address (or resolvable host name) of the Turbonomic instance. |
| port      | the port number. Default is 443 (for https) or 80 (for http).                  |
| base_path | the URI base of the REST API. Default is "/vmturbo/rest".                        |

For example, to list the known clusters, you can use the enviroment variable approach ...

```
$ export TURBO_CREDENTIALS="mickey.mouse:good-boy-pluto@10.11.12.13"
$ tbutil list clusters -l
```

or the command line argument approach ...

```
$ tbutil mickey.mouse@good-boy-pluto@10.11.12.13 list clusters -l
```

or the default block "save credentials" approach ...

```
$ tbutil save credentials
$ tbutil list clusters -l
```

or use an explict "save credentials" block ...

```
$ tbutil @testlab save credentials
$ tbutil @testlab list clusters -l
```

or use a credentials block named in the environment variable ...

```
$ TURBO_CREDENTIALS="@testlab"
$ tbutil save credentials
$ tbutil list clusters -l
```

The IP address (and optionally; the port) can be modified when using the "@xxxx" syntax, to allow the same username and password to be used for a different instance. The syntax looks like this..

```
$ tbutil @testlab:10.10.13.227 list clusters -l
$ tbutil @testlab:10.10.13.227:1443 list clusters -l
```

This allows the credentials saved using the "@testlab" key to be used to access the turbonomic instance at 10.10.13.227 (and optionally at a different port)

To change just the port, leave the IP address out and use two colons..

```
$ tbutil @testlab::1443 list clusters -l
```

### SSH and MySQL DB Credentials (V6/Classic instances)

In order to use the tbutil/tbscript features that allow access to a remote Turbonomic instance's database and/or file system, you need set the SSH and MySQL credentials. This is done using two variants of the "save credentials" command as follows..

```
tbutil @key save ssh credentials
tbutil @key save db credentials
```

Note: when running `tbutil` or `tbscript` on the Turbonomic instance itself, you should NOT configure SSH credentials.


### Storing credentials using a non-interactive script.

When you run any of the "save credentials" family of sub commands, you can provide the answers to the questions using environment variables. If all the required variables are defined, the credential saving can be fully non-interactive. If you miss any out then those particular settings well be prompted for. The environment variables used for this purpose are the "TURBO_CRED_" ones.

See the output of "tbutil help env-vars TURBO_CRED_" for a description of the supported variables.
