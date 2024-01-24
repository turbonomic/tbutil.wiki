# **TbUtil 3.4 - Wiki Home Page**

Date: mar. 23 janv. 2024 16:45:53 CET

:warning: :warning: <span style="color: red;">*TbUtil is **NOT** supported and comes with no SLA. It's to be used "as-is" as no new features or bug corrections are planned since December 2023. If you need new features or bug corrections, please contact your IBM representative.*</span> :warning: :warning:

**Popular pages**:
[Commands](SubCommands) |
[Hot/Warm](K8S-HOTWARM) |
[Installation](K8S-INSTALL) |
[IWO](IWO) |
[Plugins](PLUGINS) |
[REST API](API) |
[Scripting](_tbscript-intro) |
[SSO/SAML](sso) |
[TAR](K8S-ADOPTION) |
[Yaml Maker](yamlmaker)

Welcome to the TbUtil documentation wiki!

"tbutil" is a swiss-army-knife command line utility for accessing a running Turbonomic instance using the REST API (and a variety of other access methods). The utility provides a number of low and high level function abstractions. Help on the available sub-commands is available by running `tbutil` with no arguments.

64-bit executable binaries are available for the Linux, MAC (aka "Darwin") and Windows operating systems.

The tool is written in the Golang and JavaScript languages.

TButil includes an embedded JavaScript engine that can be used to format the output of queries or drive the API directly. A slightly extended instance of the pure-go "[OTTO](Otto)" JavaScript engine is used for this purpose. Note: "[OTTO](Otto)" is *not* "NODEJS", and attention has been paid to keep the writing of scripts as simple as possible (there is no need to wrestle with the complexities of asynchronous I/O or promises).


## Documentation

* [Introduction to TbUtil](README)
  * [Command line conventions](_cmd_conventions)
  * [Usage examples](_examples)
  * [Environment variables used by TbUtil](_environ)
  * [Files used by TbUtil](_files)
  * [Change Log](changelog)
* Download, Installing and Configuring TbUtil
  * [Quick install instructions](QUICK-INSTALL) - when **not** using a pre-packaged Pod.
  * [Installing for IWO](IWO)
  * [Pre-packaged Pod installation](K8S-INSTALL)
* [TbUtil Credential handling](Credentials).
* [TbUtil and SSO/SAML](SSO)
* [TbUtil sub commands](SubCommands)
* TbUtil pre-packaged Pods
   * [Pod installation instructions](K8S-INSTALL)
   * [yamlmaker tool](yamlmaker)
   * [Internals of the TbUtil Pods](K8S-INTERNALS)
   * Ready to use flavours
      * [Adoption Review](K8S-ADOPTION) - aka "Health Check" - automated documentation creator (for Turbonomic field staff use).
      * [Hot-Warm backup](K8S-HOTWARM).
      * [Report Mailer](K8S-REPORTMAILER) - extract PDFs and CSVs from Grafana reports, and mail at configured times.
   * Foundational PODs for building use cases on.
      * Base Pod (TbUtil with no additional features or plugins).
      * [Action Script foundation](K8S-ACTIONSCRIPTS).
      * [ChromeDP](K8S-CHROMEDP) - take UI screen shots from the command shell.
      * Full Pod (all TbUtil binaries in one place).
* TbUtil scripting
   * [A brief introduction](_tbscript-intro)
   * [TbScript's Otto JavaScript interpreter](Otto)
   * [TbScript's embedded JS Underscore library v1.4.4](https://cdn.statically.io/gh/jashkenas/underscore/1.4.4/index.html)
   * [ECMA Script 6 features supported in TbScript](JsExtensions)
   * [Add-in functions for TbScript](JS-ADDINS)
   * [Scripting Example: Running Plans using TbScript](RUNNING-PLANS)
   * [REST API error handling](_api-error-handling)
   * Plug-Ins that provide access to third party APIs or file types for TbUtil scripts.
      * [Introduction to creating new TbUtil Plugins](PLUGINS)
      * [ArangoDB plugin](arangodb-plugin)
      * [ChromeDP Plugin](chromedp-plugin)
      * [EXCEL plugin](excel-plugin)
      * [Image plugin for TbUtil](img-plugin)
      * [Kubernetes Plugin](k8s-plugin)
      * [MySQL Plugin](mysql-plugin)
      * [PDF Plugin](pdf-plugin)
      * [SMTP Plugin](smtp-plugin)
      * [SqLite3 Plugin](sqlite3-plugin)
      * [SYS Plugin](sys-plugin)
      * [vCenter plugin](vcenter-plugin)
      * [XML Plugin](xml-plugin)
* Tutorials
  * [Configuration export and import](_export-import)

## License

TBUtil is built in the GO language from opensource components. Tbutil and the majority of its componets are licensed with the [Apache License V2.0 (Jan 2004)](https://github.com/turbonomic/tbutil/tree/master/LICENSE), but some use different licenses.

The component license files and source code (where the license mandates that it is provided) can be browsed [here](https://github.com/turbonomic/tbutil/tree/master/licenses).
