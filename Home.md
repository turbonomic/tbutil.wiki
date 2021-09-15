# **TbUtil 2.0j - Wiki Home Page**

Date: Wed 15 Sep 14:46:08 BST 2021

Welcome to the TbUtil documentation wiki.

## Documentation

* [Introduction to TbUtil](README)
* Download, Installing and Configuring TbUtil
  * [Quick install instructions](QUICK-INSTALL) - when **not** using a pre-packaged Pod.
  * [Installing for IWO](IWO)
  * [Pre-packaged Pod installation](K8S-INSTALL)
* [TbUtil Credential handling - the full picture](Credentials).
* [TbUtil sub commands](SubCommands)
* TbUtil pre-packaged Pods
   * [Pod installation instructions](K8S-INSTALL)
   * [Internals of the TbUtil Pods](K8S-INTERNALS)
   * Pod Flavours
      * Base Pod (TbUtil with no additional features or plugins).
      * [Action Script foundation](K8S-ACTIONSCRIPTS).
      * [ChromeDP](K8S-CHROMEDP) - take UI screen shots from the command shell.
      * [Flexera Integration](K8S-FLEXERA).
      * [Hot-Warm backup](K8S-HOTWARM).
      * Full Pod (all feature pods combined into one).
* TbUtil scripting
   * [TbScript's Otto JavaScript interpreter](Otto)
   * [ECMA Script 6 feature support in TbScript](JsExtensions)
   * [JavaScript Add-in functions for TbScript](JS-ADDINS)
   * [Scripting Example: Running Plans using TbScript](RUNNING-PLANS)
   * [Turbonomic REST API documentation for TbUtil](API)
   * Plug-Ins that provide access to third party APIs or file types for TbUtil scripts.
      * [Introduction to creating new TbUtil Plugins](PLUGINS)
      * [API V1 plugin](apiv1-plugin)
      * [ArangoDB plugin](arangodb-plugin)
      * [ChromeDP Plugin](chromedp-plugin)
      * [EXCEL plugin](excel-plugin)
      * [Kafka plugin](kafka-plugin)
      * [MySQL Plugin](mysql-plugin)
      * [PDF Plugin](pdf-plugin)
      * [SMTP Plugin](smtp-plugin)
      * [SqLite3 Plugin](sqlite3-plugin)
      * [SYS Plugin](sys-plugin)
      * [vCenter plugin](vcenter-plugin)
      * [XML Plugin](xml-plugin)

## License

TBUtil is built in the GO language from opensource components. Tbutil and the majority of its componets are licensed with the [Apache License V2.0 (Jan 2004)](https://github.com/turbonomic/tbutil/tree/master/LICENSE), but some use different licenses.

The component license files and source code (where the license mandates that it is provided) can be browsed [here](https://github.com/turbonomic/tbutil/tree/master/licenses).
