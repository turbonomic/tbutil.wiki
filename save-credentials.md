NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

### save [iwo|db|ssh|all|local] credentials

The 'save credentials' commands request the credential information from the user interactively and save it (by default) in the file '$HOME/.tbutilrc' against the credential_key specified on the command line (or '@default' if none was specified).

This file will then be used as the source of credentials when the utility is run without credentials being specified on the command line or environment, or when a credential_key (preceded by "@") is specified.

The name of the file used can be changed by setting the environment variable `TURBO_CREDENTIALS_FILE`.

Only limited validation of the answers is performed, so errors made when entering the fields will be detected only when they are used to establish a connection.

The command syntax is..

```
tbutil [{cred}] save [iwo|db|ssh|all|local] credentials [-help] [-advanced]

```

#### rest api credentials

```
tbutil [@cred] save [local] credentials [-help] [-advanced]
```

This command saves the credentials needed to access the Turbonomic REST API.

It asks for the following fields:

- Protocol (must be 'http' or 'https')                  - *advanced mode only*
- Host name or IP address
- Port number (blank to use the default protocol port)  - *advanced mode only*
- URI path (blank to use the default '/vmturbo/rest')   - *advanced mode only*
- API/UI User name and Password

The password is entered with echo turned off, and it is stored in the file using AES encryption.

If the `local` option is used in a pod deployment, the the credentials are saved for the Turbonomic instance in which the tbutil pod is running.


#### IWO credentials

```
tbutil [@cred] save iwo credentials
```

Save the credentials required for access to an IWO instance.


#### SSH credentials

```
tbutil [@cred] save ssh credentials [-help] [-advanced]
```

The "save ssh credentials" command saves credentials for accessing the ssh service on the Turbonomic instance. This is used for accessing the MySQL DB (or other features) on the instance platform using tunnels.

The command asks the following questions..

- SSH user login name
- SSH authentication type (1:password, 2:certificate, 3:agent)
- SSH login password (for auth type 1 only)
- SSH private key file (for auth type 2 only)
- SSH port (default is 22. Can include a host name if different from the API host) *advanced mode only*

#### DB credentials

```
tbutil [@cred] save db credentials [-help] [-advanced]
```

This command saves the credentials needed when accessing the MySQL database on the Turbonomic instance. A number of different connection styles are supported.

The command asks the following questions and presents some information to help you select the best answers.

- MySQL DB name
- MySQL DB LoginName (default='vmtreader')
- MySQL DB password
- MySQL Connection type
    - 1=direct/local
    - 2=direct/remote
    - 3=ssh tunnel for Classic
    - 4=ssh tunnel for XL
- MySQL Service Port (default=3360)

#### All credentials

```
tbutil [@cred] save all credentials [-help] [-advanced]
```

This command runs all three commands listed above as a single command.

#### Non-interactive use

You can specify the answers to any of the questions asked by these commands by using
the following environment variables...

| Variable | Description |
| -------- | ----------- |
| TURBO_CRED_PROTOCOL    | (Advanced mode only) The REST API protocol (http or http). |
| TURBO_CRED_HOST        | The host name or IP of the Turbonomic instance. |
| TURBO_CRED_PORT        | (Advanced mode only) The port at which the REST API can be reached. |
| TURBO_CRED_PATH        | (Advanced mode only) The URI base path. By default this is "/vmturbo/rest". |
| TURBO_CRED_USER        | The user name used to access the REST API. "administrator"is the standard admin user. |
| TURBO_CRED_PASS        | The REST API password. |
| TURBO_CRED_SSH_USER    | The SSH user name . |
| TURBO_CRED_SSH_AUTH_TYPE | The type of SSH authentication.<br>1: direct/local<br>2: direct/remote<br>3: ssh tunnel<br>4: ssh tunnel for XL |
| TURBO_CRED_SSH_PASS    | SSH Password (for auth type 1). |
| TURBO_CRED_SSH_PORT    | (Advanced mode only) SSH service port to connect to. |
| TURBO_CRED_SSH_KEYFILE | Path name of the SSH key file (for auth type 2). |
| TURBO_CRED_DB_NAME     | Name of the MySQL database. |
| TURBO_CRED_DB_USER     | The MySQL DB user name (recommended: vmtreader). |
| TURBO_CRED_DB_PASS     | The MySQL DB password for the specified user. |
| TURBO_CRED_DB_CONNTYPE | A code that indicates the style of MySQL connection to use.<br>1: local<br>2: direct/remote<br>3: ssh-tunnel<br>4: tunnel for XL |
| TURBO_CRED_DB_PORT     | The MySQL service port number. |

**See also:**
"[[downgrade credentials|downgrade-credentials]]",
"[[upgrade credentials|upgrade-credentials]]"
