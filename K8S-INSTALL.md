# Installing TbUtil Kubernetes PODs

Select the entry from the tables below that matches the Turbonomic deployment style into which you wish to install the TbUtil pod..

## Single node OVA deployments

> **NOTE: 27 Feb 2023 - These instructions do NOT cover Turbonomic installations initially built from the 8.7.5 of later OVA, including installations upgraded from that starting point. These systems use containerd instead of docker. I am working on an approach for containerd-based installs, so keep an eye on this page for updates**

| Click                             | Container Repository        |
| --------------------------------- | --------------------------- |
| [click here](install_offline_ova) | None (off-line)             |
| [click here](install_online_ova)  | Public Docker Hub (on-line) |
| [click here](install_private_ova) | Private Repository          |


## Multi-node Kubernetes cluster deployments

| Click                                        | Container Repository        | Command line OS |
| -------------------------------------------- | --------------------------- | --------------- |
| [click here](install_online_nonova_linux)    | Public Docker Hub           | Linux           |
| [click here](install_online_nonova_windows)  | Public Docker Hub           | Windows         |
| [click here](install_private_nonova_linux)   | Private Repository          | Linux           |
| [click here](install_private_nonova_windows) | Private Repository          | Windows         |

The "Command line OS" refers to the system from which you will run the "kubectl" or equivalent commands to access the Kubernetes control plane. Installation using Mac ("Darwin") OS is not currently supported by the "yamlmaker" tool.


## Other installation types

If you want to install "TbUtil" on your laptop or in the OVA base system (or other Linux, Windows or MAC platform) without using a Kubernetes POD, then refer to [this page](QUICK-INSTALL).
