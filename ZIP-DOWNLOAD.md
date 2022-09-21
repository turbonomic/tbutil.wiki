NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# TbUtil 3.0d Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v3.0d/tbutil-3_0d-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-3_0d-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-3_0d-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0d/tbutil-3_0d-linux.zip) | 55e9e2c3926d969a649eaf4869c3c026 |
| 64-bit Apple Mac | [tbutil-3_0d-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0d/tbutil-3_0d-mac.zip) | a375e20bb0e43894322ce60724375b14 |
| 64-bit Windows | [tbutil-3_0d-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0d/tbutil-3_0d-windows.zip) | e4721d12d26efe1cf4c0a6478f7a1c65 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
