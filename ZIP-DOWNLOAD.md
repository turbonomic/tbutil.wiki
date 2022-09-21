# TbUtil 3.0e Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v3.0e/tbutil-3_0e-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-3_0e-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-3_0e-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0e/tbutil-3_0e-linux.zip) | 99db903b059444ca65646f95fc31b248 |
| 64-bit Apple Mac | [tbutil-3_0e-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0e/tbutil-3_0e-mac.zip) | 18fb64935efe101c7308658dcec1faba |
| 64-bit Windows | [tbutil-3_0e-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0e/tbutil-3_0e-windows.zip) | 916e2f6ed3db5ff5cb7987a5244d8498 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
