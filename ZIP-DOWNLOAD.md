# TbUtil 3.0f Download

The ZIP files listed below allow installation in use-cases _other than_ the [pre-packaged Kubernetes PODs](K8S-INSTALL). For example: you can install on the OVA installation base VM or your Laptop. Please see [QUICK-INSTALL](QUICK-INSTALL) for instructions on installing and configuring TbUtil using these zip files.

You can download the file by clicking one of the links in the table below in your browser or using a command like `wget` or `curl` to access the linked URL.

Note: If you use `curl` then you **must** use both the "-L" and "-O" options like this..

```bash
curl -L -O https://github.com/turbonomic/tbutil/releases/download/v3.0f/tbutil-3_0f-linux.zip
```

Once downloaded, please confirm the checksum of the file before unzipping it by using the "md5sum" command and checking that the value printed matches the one shown in the `Md5Sum` column of the table below.

For example:

```bash
md5sum tbutil-3_0f-linux.zip
```

| Platform | URL | Md5Sum |
| -------- | --- | ------ |
| 64-bit Linux | [tbutil-3_0f-linux.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0f/tbutil-3_0f-linux.zip) | 6667f13f893ea6a9820bf4ce525cdacb |
| 64-bit Apple Mac | [tbutil-3_0f-mac.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0f/tbutil-3_0f-mac.zip) | 8ab9c9466d6691cd9df3a703f54931a5 |
| 64-bit Windows | [tbutil-3_0f-windows.zip](https://github.com/turbonomic/tbutil/releases/download/v3.0f/tbutil-3_0f-windows.zip) | 2d0681e3dd89793db8c35dc411f1a8f7 |

*Note: if you get a "file not found" error, it is probably because the specific version you are trying to download has been withrdrawn in favour of a more up to date one - so please *dont* book-mark the URLs of the zip files above, but bookmark this page instead.*
