NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Usage Examples

## Get usage help

Just run "tbutil" with no arguments to get a high-level usage summary.

```text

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
