# TbUtil 3.0h Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v3.0h/tbutil-3_0h-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-3_0h-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-3_0h-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0h/tbutil-3_0h-linux.zip) | a4f6d67ae5c67159c46f5ae1ecd87cd1 |
| 64-bit Apple Mac | [tbutil-3_0h-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0h/tbutil-3_0h-mac.zip) | 829a215cc15b697b254405be377a7bb9 |
| 64-bit Windows | [tbutil-3_0h-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0h/tbutil-3_0h-windows.zip) | 1451ece003a2e232c1c6f27997394306 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
