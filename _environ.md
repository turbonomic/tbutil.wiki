NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Environment variables

Tbutil understands and uses a number of environment variables. You can obtain a list of these with a brief description of each by running the command:

```
tbutil help env_vars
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

## Recognised variables (as listed by `tbutil help env_vars`).

### ARGV0

The name of the tbutil or tbscript binary being executed.

### CONSUL_SERVICE_HOST

The host name or IP address at which the consul service can be accessed (no default value).

### CONSUL_SERVICE_PORT

The port number at which the consul service can be accessed (no default value).

### DEBUG

Set this env var to any non-blank value to turn REST API tracing on.

### HOME

The user's home directory. This is used in determining the default values for various configuration values.

### HTTP_PROXY, HTTPS_PROXY

If set, these variables should contain the URLs of the proxies for HTTP and HTTPS connections respectively.

### NO_PROXY

This variable should contain a comma-separated list of domain extensions proxy should not be used for. For
instance, if the value of no_proxy is ‘.mit.edu’, proxy will not be used to retrieve documents from MIT.

### PATH

The system path, used to locate binaries and plugins.

### SSH_AUTH_SOCK

Standard linux variable, used to configure agent authentication for SSH.

### STRICT

Set this env var to any value to cause the REST API library to throw an error if REST end-point options are specified that are not declared in swagger.

### TBPLUGINPATH

The list of directories (delimited by ':' on linux and mac or ';' on windows) in which "tbutil" looks for plugin binaries, loaded with the "plugin" function. The default is (where 'PROGDIR' is the directory from which tbutil itself has been loaded)..

PROGDIR:tbplugin.d:$HOME/tbplugin.d:/usr/local/lib/tbplugin.d

### TBSCRIPTPATH

The list of directories (delimited by ':' on linux and mac or ';' on windows) in which "tbscript" looks for scripts (when the '-p' option in used) and for modules loaded with the "require" function. The default (on
linux and MAC) is..

tbscript.d:$HOME/tbscript.d:/usr/local/lib/tbscript.d

### TURBO_API_TARGET (read-only)

This variable is pre-popluated with the Turbonomic API target version against which Tbutil has been built.

### TURBO_ASSERT_MAX_VERSION

When running "save credentials" and if this env var is set then tbutil will check that the software version is the specified value or lower. The specified version must consists of three numbers delimited by full stops, like this: "7.22.5"

### TURBO_ASSERT_MIN_VERSION

When running "save credentials" and if this env var is set then tbutil will check that the software version is the specified value or higher. The specified version must consists of three numbers delimited by full stops, like this: "7.22.5"

### TURBO_ASSERT_MODEL

When running "save credentials" and if this env var is set then tbutil will check that the instance matches the specified model type. Valid values are "classic" or "xl".

### TURBO_ASSERT_PLATFORM

When running "save credentials" and if this env var is set then tbutil will check that the instance matches the specified platform type. Valid values are "turbo" or "cwom".

### TURBO_ASSERT_USER_ROLE

When running "save credentials" and if this env var is set then tbutil will check that the user entered has one of the roles listed in this env var. The env var value must be a list of role name delimited by pipe characters, like this: "administrator|observer".

### TURBO_ASSERT_VERSION

When running "save credentials" and if this env var is set then tbutil will check that the software version is the specified value. The specified version must consists of three numbers delimited by full stops, like this: "7.22.5"

### TURBO_BRANDING_PRODUCT

This is the string used to name the instance product in various messages displayed by tbutil.

### TURBO_BUILD_DATE (read-only)

The date on which Tbutil was built.

### TURBO_CACHE_DIR

The name of a directory used to contain files created and references by the API transaction caching mechanism.

### TURBO_CACHE_TIME

The length of time for which cached transactions are valid (specified in the golag time.Duration syntax).

A duration string is a possibly signed sequence of decimal numbers, each with optional fraction and a unit suffix, such as "300ms", "-1.5h" or "2h45m". Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h". 

### TURBO_COLOR_xxxx

### TURBO_CONSUL_KV_ROOT

Thr consul URL root at which the tbutil records are located.

### TURBO_COMMIT (read-only)

The GIT commit hash code for this version of tbutil.

### TURBO_COMMIT_DATE (read-only)

The date on which this tbutil version was committed to GIT.

### TURBO_COOKIES_DIR

The path of the directory in which the Turbonomic client API stores HTTP cookie files.

The defailt is "$HOME/.tbutilcookies.d" (on Linux and Mac) or "%USERPROFILE%/.tbutilcookies.d" (on Windows).

### TURBO_CRED_DB_NAME

The name of the MySQL database (recommended: "vmtdb"). This can be used to provide the value to "save db credentials" and skip the interactive prompt.

### TURBO_CRED_DB_USER

The MySQL DB user name (recommended: "vmtreader").  This can be used to provide the value to "save db credentials" and skip the interactive prompt.

### TURBO_CRED_DB_PASS

The MySQL DB password for the specified user.  This can be used to provide the value to "save db credentials" and skip the interactive prompt.

### TURBO_CRED_DB_CONNTYPE

A code that indicates the style of MySQL connection to use. (1: local, 2:direct/remote, 3:ssh-tunnel, 4:tunnel for XL).  This can be used to provide the value to "save db credentials" and skip the interactive prompt.

### TURBO_CRED_DB_PORT

The MySQL service port number.  This can be used to provide the value to "save db credentials" and skip the interactive prompt.

### TURBO_CREDENTIAL_KEY_FILE

### TURBO_CREDENTIAL_KEY_TYPE

### TURBO_CREDENTIALS

The credentials to use when accessing the Turbonomic instance if none are provided on the command line. This should contain a string of one of the following syntaxes..

- @name
- @name:host_or_ip[:port]
- user:password@host_or_ip[:port][/path]

The default (if the env var is not populated) is "@default".

### TURBO_CREDENTIALS_FILE

The path name of the file from which credentials are taken when a credential key starting with "@" is used on the tbutil or tbscript command line (or in a JS script call to the "newClient()" function).

If not specified, the assumed default is "$HOME/.tbutilrc" (Linux and Mac) or "%USERPROFILE%/.tbutilrc" (Windows).

The file this refers to is JSON formatted.

### TURBO_CRED_HOST

The API host name to use when running "save credentials" non-interactively.

### TURBO_CRED_PASS

The API password to use when running "save credentials" non-interactively.

### TURBO_CRED_PATH

The API endpoint path to use when running "save credentials" non-interactively.

### TURBO_CRED_PORT

The API TCP port number to use when running "save credentials" non-interactively.

### TURBO_CRED_PROTOCOL

The API protocol (http or https) to use when running "save credentials" non-interactively.

### TURBO_CRED_SKIP_TESTS

Set this to "yes" to skip testing of credentials during "save credentials" commands.

### TURBO_CRED_USER

The API user name name to use when running "save credentials" non-interactively.

### TURBO_CRED_SSH_AUTH_TYPE

The type of SSH authentication. (1:password, 2:certificate, 3:agent).  This can be used to provide the value to "save ssh credentials" and skip the interactive prompt.

### TURBO_CRED_SSH_KEYFILE

Path name of the SSH key file (for auth type 2). This can be used to provide the value to "save ssh credentials" and skip the interactive prompt.

### TURBO_CRED_SSH_PASS

The MySQL DB password for the specified user. This can be used to provide the value to "save ssh credentials" and skip the interactive prompt.

### TURBO_CRED_SSH_PORT

(Advanced mode only) SSH service port to connect to. This can be used to provide the value to "save ssh credentials" and skip the interactive prompt.

### TURBO_CRED_SSH_USER

The SSH user name. This can be used to provide the value to "save ssh credentials" and skip the interactive prompt.

### TURBO_CRYPTO_KEY_FILE

The name of the file that contains the encryption key used by the "tbutil crypt" command for placing encrypted passwords (and other secrets) into exported configuration records prior to import. The file itself is managed using the menu presented by the "tbutil crypt" command.

The value is "$HOME/.tbutilkey" (Linux or Mac) or "%USERPROFILE%/.tbutilkey" (Windows).

### TURBO_DEBUG_HISTORY_FILE

The path name of the debugger history file. By default it is $HOME/.tbutildebughistory (Linux and Mac) or %USERPROFILE%/.tbutildebughistory (Windows). This is where the tbscript interactive debugger stores commands entered on stdin, allowing them to be replayed easily.

### TURBO_ENFORCE_PAGINATION

A debugging/testing aid. Set this to "woops" to cause any API call that supports pagination but is not called using it to stop the script with a "woops" message. Set it to any other value to cause the call to throw an error. If the variable is not set then the check is not performed.

### TURBO_FACT_LIFETIME

How long Turbo REST API persistent facts are valid for, expressed as a golang time.Duration string. The
default value is "30m".

### TURBO_FORCE_COLOUR

Forces colour escape sequences to be used even if the standard output is not a terminal.

(note the British spelling of the word "COLOUR").

### TURBO_HIDE_API_PASSWORD

If the value of this env var is "no", then "save credentials" does not hide the REST API password while it is being typed (otherwise the password is hidden, if possible).

### TURBO_HIDE_DB_PASSWORD

If the value of this env var is "no", then "save db credentials" does not hide the REST API password while it is being typed (otherwise the password is hidden, if possible).

### TURBO_HIDE_PASSWORD

Setting this to "no" is equivalent to setting all of TURBO_HIDE_API_PASSWORD, TURBO_HIDE_DB_PASSWORD and TURBO_HIDE_SSH_PASSWORD to "no".

### TURBO_HIDE_SSH_PASSWORD

If the value of this env var is "no", then "save ssh credentials" does not hide the SSH password while it is being typed (otherwise the password is hidden, if possible).

### TURBO_HTTP_TIMEOUT

The timeout applied to the REST API exchanges (including connections and any redirections). The valid syntax for this variable is that understood by the "GOLang" time.ParseDuration function.

A duration string is a possibly signed sequence of decimal numbers, each with optional fraction and a unit suffix, such as "300ms", "-1.5h" or "2h45m". Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h". 

### TURBO_INITSCRIPT

The name of a JS file that should be loaded and executed before the requested subcommand's code. This only works for JS-coded subcommands and is provided primarily to allow setting up mocking for test purposes.

### TURBO_ISSUE_FILE

### TURBO_ISSUE_KEY

### TURBO_JS_DEBUG

If this variable is set to "on", then the interactive debugger is enabled. It will be started when the keyword "debugger" is encountered in the JS source code.

If it is blank, undefined or "off" then the debugger is disabled.

No other values are valid.

### TURBO_LOG

Configures the default logger. See "new Logger()" function documentaiton for details of possible values. If no value is specified, this is equivalent to using "off".

### TURBO_MACHINE_ID_FILE

This needs to be set when running tbutil (etc) on systems such as docker containers that do not provide a machine ID. It defines the name of the file that tbutil will use to create, store and read a random pseudo machine Id. If the variable is not populated and there is no OS-supplied machine ID, then tbutil will fail to load.

### TURBO_ONLY_ALLOW_GET

REST API calls for methods other than "GET" are blocked unless they are mocked. This feature is provided to provide a safety net during testing.

### TURBO_SOURCE_DIR

For development "dynamic" builds only - the name of the directory where the "commands", "js" and "jsmodules" folders reside.

### TURBO_TABLE_STRIPE

By default, excel tables created using the "-x" option and the writeTable() function use a light grey stipe background for every other row. Setting this variable to "off" turns striping off.

### TURBO_TABLE_TITLE

This env var can be used to add a title (and the Turbonomic Logo) to Excel sheets created using the "-x" option or writeSheet() function.

### TURBO_TAG (read-only)

The GIT tag against which this version of tbutil has been built.

### USERPROFILE

On a Windows system, this is the equivalent of the $HOME variable in linux. It gives the default location for a number of the tool's configuration files.


