NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# TbUtil Command line conventions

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
$ tbutil -x actions.xlsx list actions Market
.. etc ..
```
