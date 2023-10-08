## Prerequisite

1. Windows, Linux or Mac, the software supports all.
2. Download and Install [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) or [VMWare Workstation](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html) (VMWare Player may not support Internal Network).

**NOTE:** This guide assumes you are using VMWare Workstation. The steps for VirtualBox is mostly the same, except the naming.

---




## Setup a new Virtual Machine:

**1. Use Typical Configuration**

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/1_VMConf.png)

**2. Use ISO Image**
> Download an ISO image of a Linux OS and select it here. Some choices I'd recommend: 
- Ubuntu 22.04 [Desktop](https://ubuntu.com/download/desktop/thank-you?version=22.04.3&architecture=amd64) or [Server](https://ubuntu.com/download/server)
- Any [Linux Mint variant](https://linuxmint.com/download.php)
- [Linux Mint Debian-12 Edition](https://linuxmint.com/download_lmde.php)
- [BunsenLabs based on Debian 11](https://ddl.bunsenlabs.org/ddl/beryllium-1-amd64.hybrid.iso)  **<-- My choice**

> Use Ubuntu Desktop or Linux Mint for the most convenience; BunsenLabs for the most lightweight but harder to use. Note that this script repo is for Debian/Ubuntu-based only.

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/2_ISO.png)


**3. Select Guest OS**

> Choose Linux and either Ubuntu 64-bit or Debian 11.x/12.x 64-bit here.

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/3_OSType.png)

**4. Name and location**

> DIY, no need to explain

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/4_VMLoc.png)

**5. Disk size**

> 30GB is most optimal, 15GB if your storage is running out (Note, Ubuntu 22 _REQUIRES_ 25GB+). It is expandable later on.

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/5_DiskSize.png)

**6. Customize Hardware**

> You will be greeted with a summary; click `Customize Hardware`.

> Click `+ Add` -> `Network Adapter`. Then select LAN segment in the right hand side. If the selection is empty, click the button below, then `Add`, and name it anything (the name isn't important, its existence is).

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/6_custHW.png)

## Boot the Virtual Machine

> This step is simply just: read the instruction, install them as told.

> Remember to set username to `hduser`, domain/hostname or computer name to `namenode`. You can change the latter, later.

> FAQs:
- Q: it asks for which Internet adapter (Debian). What to select?
- A: You can see the VM status bar at the bottom-right of the window here. Disconnect the second Internet adapter.

![bigdata_setup-cluster_assets_disable-2nd-adapter](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/7_faq_2adapters.png)

## Clone the VM

> After you have the VM setup and booted, you can use the cloning function of the VM software. Please use `full clone` option if presented.

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/8_cloneVM.jpg)


## Configure Internal Network

<TO BE FILLED IN FOR UBUNTU-BASED DISTRO>

<NOTE: set 2nd Ethernet -> static IP

- for namenode use 10.0.0.2 and subnet 255.0.0.0 (8)
- for datanode1 use 10.0.0.10; subnet 255.0.0.0 and gateway 10.0.0.2.
- for datanode2 use 10.0.0.11; subnet 255.0.0.0 and gateway 10.0.0.2.

![image](https://github.com/almondnguyen/project_bigdata_setup-cluster/blob/908f9c75b1664a069a7b1e42f9a4d86037eec7bd/assets/setup-vm/9_staticIP.png)
