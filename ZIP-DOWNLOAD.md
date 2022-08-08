# TbUtil 2.1b Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v2.1b/tbutil-2_1b-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-2_1b-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-2_1b-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v2.1b/tbutil-2_1b-linux.zip) | 53626b02acb0f90863c81d72e7dd9aa0 |
| 64-bit Apple Mac | [tbutil-2_1b-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v2.1b/tbutil-2_1b-mac.zip) | 25fb9bb3e5f052281c287e0f8c7e7e86 |
| 64-bit Windows | [tbutil-2_1b-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v2.1b/tbutil-2_1b-windows.zip) | 7c3d1a236f915a2b00a02d8203660bc0 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
