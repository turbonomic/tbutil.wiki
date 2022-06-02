# TbUtil 2.0u Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v2.0u/tbutil-2_0u-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-2_0u-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-2_0u-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v2.0u/tbutil-2_0u-linux.zip) | 29249d7e80a924320bd8cba91fca5f87 |
| 64-bit Apple Mac | [tbutil-2_0u-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v2.0u/tbutil-2_0u-mac.zip) | 3a49e26cdf63cda267c6a3b622c1d137 |
| 64-bit Windows | [tbutil-2_0u-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v2.0u/tbutil-2_0u-windows.zip) | bca74187ebf4a90c9aef1746ac576bd7 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
