# Usage Examples

## Get usage help

Just run "tbutil" with no arguments to get a high-level usage summary.

```text
TBUTIL: Unsupported Software, Copyright (C) Turbonomic 2018,2019,2020,2021,2022
Issued To   : chris.lowth@turbonomic.com
GIT Tag     : 2.1b
Commit Hash : a627eeb1a7332649bf355bba1f92e0e747ecf8f3
Commit Time : 2022-08-08 11:12:19 +0100
Build Time  : 2022-08-08 11:15:25 +0100
(use "tbutil -version" for more version info)

Usage:
  tbutil [{cred}] accept|reject action {action_uuid}
  tbutil [{cred}] create|delete|export|import|list|lint|logging|print|psql|reset|screenshot [-help] ...
  tbutil [{cred}] delete|post|put [-j|-s ..|-y] [-jsfilter ..] {path} < {json_body_file}
  tbutil [{cred}] get swagger
  tbutil [{cred}] get [anon] [-j|-s ..|-y] [-jsfilter ..] {path}
  tbutil [{cred}] ping [-sql|-ssh|-isXL|-isIWO|-isCWOM|-user]
  tbutil [{cred}] rediscover|validate target [-by-name] {target_id_or_name} ...
  tbutil [{cred}] shell {arguments} ...
  tbutil [{cred}] sql [-help|-test] [-j|-s ..|-y|-x ..] [-columns ..] [-o {csv_file}] {sql_file} [{arg} ...]
  tbutil [{cred}] what [-help] {method} {url}
  tbutil crypt [ -create-key | -delete-key | -target {file} | -user {file} | -proxy {file} | -encode [{clear_text}] ]
  tbutil help [{keyword}|all|env_vars|functions]
  tbutil opensource licenses

  tbutil [{cred}] -s|script [-p] {js-file-name} [{arguments} ...]

Options:
  -by-name    : the item is specified by display name rather than uuid
  -columns    : list of column numbers to show (comma delimited, starting at 0)
  -create-key : create the encryption key file
  -delete-key : delete the encryption key file
  -encode     : display the encoded version of the clear text
  -help       : display help about the sub command (only those with the option shown)
  -isCWOM     : print 'true' if the instance is running CWOM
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
