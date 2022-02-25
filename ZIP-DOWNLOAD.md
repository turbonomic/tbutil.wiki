# TbUtil 2.0p Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v2.0p/tbutil-2_0p-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-2_0p-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-2_0p-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v2.0p/tbutil-2_0p-linux.zip) | efd2535a42057226a93dd26344e9d953 |
| 64-bit Apple Mac | [tbutil-2_0p-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v2.0p/tbutil-2_0p-mac.zip) | 53c9be639a2221621a7027a157120338 |
| 64-bit Windows | [tbutil-2_0p-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v2.0p/tbutil-2_0p-windows.zip) | a7b70bdc2782de2b2053676187723cc0 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
