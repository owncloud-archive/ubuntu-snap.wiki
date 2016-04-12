## Requirements

* 4GB RAM (more is better)
* Multi-core processor
* 8GB+ HD. You will need a minimum of 10GB of space to comfortably work on the ownCloud snap

## Installing a development environment

## Windows

1. Install [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)
1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
1. Open "Command Prompt" 
1. Convert the image to the VDI format using: `VBoxManage convertdd amd64-all-snap.img snappy.vdi --format VDI`
1. Grow the disk so that new snaps can be built: `VBoxManage modifyhd snappy.vdi --resize 10500`
1. Create a 4GB RAM, 4 core virtual machine in VirtualBox using the newly created snappy.vdi as the hard drive
1. Create a NAT rule
	```
	Name    Protocol     Host IP       Host Port    Guest IP      Guest Port
	SSH     TCP          127.0.0.1     2222         10.0.2.15     22
	```

1. Start the VM
1. Start a SSH session to 127.0.0.1:2222 and login using ubuntu/ubuntu: `ssh -p 2222 ubuntu@127.0.0.1'
1. Resize the partition: `sudo resize2fs /dev/sda3 10G`
1. Update the distribution: `sudo snappy update`
1. Reboot: `sudo snappy reboot`

### Linux

1. Install [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)
1. Download the AMD64 image: http://people.canonical.com/~mvo/all-snaps/amd64-all-snap.img.xz
1. Open a terminal 
1. Convert the image to the VDI format using: `VBoxManage convertdd amd64-all-snap.img snappy.vdi --format VDI`
1. Grow the disk so that new snaps can be built: `VBoxManage modifyhd snappy.vdi --resize 10500`
1. Create a 4GB RAM, 4 core virtual machine in VirtualBox using the newly created snappy.vdi as the hard drive
1. Under Network -> portforwarding, create the following NAT rule:
	```
	Name    Protocol     Host IP       Host Port    Guest IP      Guest Port
	SSH     TCP          127.0.0.1     2222         10.0.2.15     22
	```

1. Start the VM
1. Start a SSH session to 127.0.0.1:2222 and login using ubuntu/ubuntu
1. Resize the partition: `sudo resize2fs /dev/sda3 10G`
1. Update the distribution: `sudo snappy update`
1. Reboot: `sudo snappy reboot`

### TODO

Write guide without using a VM

### Pi

**Not recommended as you probably won't be able to compile more powerful snaps due to the very limited amount of RAM available**

1. Determine what the network address of your device is
1. Start a SSH session using the device's address and login using ubuntu/ubuntu

## Configuring your environment

### Tooling

*NOTE: There is a bug in Core right now which requires you to enter this command to make sudo work:*

```
$ sudo mount --bind /dev/pts /writable/classic/dev/pts
```

```
$ sudo snappy enable-classic
$ snappy shell classic
$ sudo apt-get install git unzip nano ccache golang-go python3
```

### Configuring ccache

This will greatly reduce the time it takes to build snaps

```
$ mkdir ~/ccachecompilers
$ ln -s /usr/bin/ccache ~/ccachecompilers/gcc
$ ln -s /usr/bin/ccache ~/ccachecompilers/g++
echo 'export CC="${HOME}/ccachecompilers/gcc"' >> ~/.bashrc
echo 'export CXX="${HOME}/ccachecompilers/g++"' >> ~/.bashrc
```
