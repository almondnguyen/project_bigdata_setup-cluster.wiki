# Setup Hadoop, YARN and MapReduce configurations

## Prerequisite
As mentioned in the README, this script repo _assumes_ the following:
- The cluster consists of 3 nodes, 1 namenode at hduser@namenode, 2 datanodes at hduser@datanode1 and hduser@datanode2.
- All VMs are running on Debian 11 or Ubuntu 22.04 based OSes. May work on other similar distros and absolutely will not work on Arch/Fedora/RHEL.
- The Internal Network is setup with namenode @ 10.0.0.2/8, datanodes @ 10.0.0.10/8 and 10.0.0.11/8 and gateway 10.0.0.2. For VMWare it'll be the LAN Segment, for VirtualBox it'll be the Internal Network.

## Let's go

### Install git
```
$ sudo apt install git -y
```

### Clone this repository
```
$ git clone https://github.com/almondnguyen/project_bigdata_setup-cluster setup-cluster -b main
```

### Change directory to the folder
```
$ cd setup-cluster
```

### Setup Namenode/Datanodes

_**1. For Namenode**_

> Confirm that your terminal shows `hduser@namenode`

> Simply run the `run_namenode.sh` in terminal, then reboot the VM.

```
$ ./run_namenode.sh
```


_**2. For Datanodes**_

> Confirm that your terminal shows `hduser@ <anything BUT NOT namenode>`

> For first datanode, input `datanode1`, for the second, `datanode2`. Due to the hardcoded nature of the script, other names are not supported. After running the below command, reboot the VM.

```
$ ./run_datanode.sh datanode2
```

### Result

1. Hadoop 3.3.6 is installed at `~/hadoop/` or `/home/hduser/hadoop/` (To change this, contact me or refer to the `components`)
2. These files (located in hadoop install folder) should have the configurations filled in"
```
- etc/hadoop/core-site.xml
- etc/hadoop/hdfs-site.xml
- etc/hadoop/yarn-site.xml
- etc/hadoop/mapred-site.xml
- etc/hadoop/namenode
- etc/hadoop/workers
```

![HDP_Namenode_0-2023-10-08-02-59-05](https://github.com/almondnguyen/project_bigdata_setup-cluster/assets/42428221/d96a2ca9-2ff1-4957-8516-282c7e56e69f)

### Running Hadoop

> the usual

```
$ sbin/start-dfs.sh
$ sbin/start-yarn.sh
```

> Site is at `namenode:9000`