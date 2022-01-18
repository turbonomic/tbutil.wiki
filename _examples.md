# Usage Examples

## Get usage help

Just run "tbutil" with no arguments to get a high-level usage summary.

```text
TBUTIL: Unsupported Software, Copyright (C) Turbonomic 2018,2019,2020,2021,2022
Issued To   : Developer
GIT Tag     : 2.0m
Commit Hash : f8407cfc68b9ea3c8dd4b3601b2ffbe211d0b575
Commit Time : 2022-01-18 14:42:16 +0000
Build Time  : 2022-01-18 14:44:18 +0000
(use "tbutil -version" for more version info)

[93m+------------------------------------------------+
|  Development version - NOT for production use  |
|  TAG 'dynamic' set                             |
+------------------------------------------------+
[0m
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

## Get the list of clusters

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

## List templates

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
