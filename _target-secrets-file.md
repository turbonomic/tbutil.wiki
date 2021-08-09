# Target secrets file.

When exporting targets using tbutil's [[export targets|export-target]] or [[export from hot|export-from-hot]] commands, you have the option of specifying the name of a JSON from which target secrets (such as passwords) can be read. This page describes that file.

In order to understand its format, we first need to understand some concepts..

Each target in Turbonomic is identified by a combination of three strings:
* A "category". Possible values include "Applications and Databases", "Cloud Native", "Hypervisor" etc. The exact set recognised by your installation depends on the probes enabled in it's configuration, but you can see them in the "Category" column when you run "`tbutil list target types`".
* A "type". Different categories support different types. Here again, the "`tbutil list target types`" command gives you all the supported values.
* A "display name". This is the name of the target seen in the UI and in the output of "`tbutil list targets -l`"

Targets have zero or more "secrets" which have a name and a value. The names of the secrets for each possible target type are also shown by the "`tbutil list target types`" command.

The target secrets file combines all these bits of information into a JSON object structure that is formatted as follows..

```json
{
    "category_name": {
        "type_name": {
            "display_name": {
                "secret_name": "value"
            }
        }
    }
}
```

Here's small example that supplies the passwords and keys for seven targets..

```json
{
    "Applications and Databases": {
        "AppDynamics": {
            "appd.example.com": {
                "password": "xxxxxxxxxxxxxxxxxxxx"
            }
        },
        "Datadog": {
            "ddog.example.com": {
                "apiKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
                "applicationKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
            }
        },
        "Dynatrace": {
            "dtrace.example.com": {
                "apiToken": "xxxxxxxxxxxxxxxxxxxxxxxxxxx"
            }
        }
    },
    "Hypervisor": {
        "Hyper-V": {
            "hp-cluster.example.com": {
                "password": "xxxxxxxxxxxxxxxxxxxxxx"
            },
            "hpv0001.example.com": {
                "password": "xxxxxxxxxxxxxxxxxxxxxx"
            }
        },
        "vCenter": {
            "vsphere1.example.com": {
                "password": "xxxxxxxxxxxxxxxxxxxxxx"
            },
            "vsphere2.example.com": {
                "password": "xxxxxxxxxxxxxxxxxxxxxx"
            }
        }
    }
}

```

If you wish to store the passwords in the file in an encrypted form, then prepend the secret name with a dollar sign and use the encypted value returned by the command "`tbutil crypt -encode PASSWORD-GOES-HERE`" as the value.

For example: for a vCenter target called "example.com" which has a password "betYouCantGuess" ..

First, obtain the encrypted form of the password by running the command...

```bash
tbutil crypt -encode "betYouCantGuess"
```

This will return a long hexadecimal string. Now take this and add it to the secrets JSON file like this...

```json
{
    "Hypervisor": {
        "vCenter": {
            "example.com": {
                "$password": "5dcbee0a7f501854858fb161a0a61004d8c7ebd91476b302b68fc750cc86d34b72aa2b3960e5a33b34e309a533f44980"
            }
        }
    }
}

```

Note that the "password" field has had a leading dollar added to it's name - this is how the software knows that the value is encrypted.

The JSON file is read using the [GO-Lang template parser](https://pkg.go.dev/text/template) which allows you to use variables for repeated strings, if that would help. Here's an example of what that could look like..

```json
{{ $vcPass := "very secret indeed" }}
{{ $hvPass := "rather hard to guess" }}
{{ $domain := "example.com" }}
{
    "Hypervisor": {
        "Hyper-V": {
            "hp-cluster.{{ $domain }}": {
                "password": "{{ $hvPass }}"
            },
            "hpv0001.{{ $domain }}": {
                "password": "{{ $hvPass }}"
            }
        },
        "vCenter": {
            "vsphere1.{{ $domain }}": {
                "password": "{{ $vcPass }}"
            },
            "vsphere2.{{ $domain }}": {
                "password": "{{ $vcPass }}
            }
        }
    }
}

```
