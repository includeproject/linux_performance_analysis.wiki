# Compiling a new box for GNU Linux Performance Analysis

###Introduction
A GNU Linux Performance Analysis box or simple a box, is compendium of tools for testing patches for the Linux kernel integrated whit a minimum installation of a GNU/Linux distribution. This compendium is used by vagrant as a base for deferents virtual machines to be used (generally) whit the virtual box application.

### Version
0.1

### Requirements

This packages are required to mount the Linux_performance box

* [Vagrant](https://www.vagrantup.com/) - Virtual machine manager
* [Virtual Box](https://www.virtualbox.org/) - Virtual machine application 
* vagrant-vguest - On command line, once vagrant is installed, run the following command ```vagrant plugin install vagrant-vbguest```

### Installation

Select the GNU/Linux distribution that fits your actual needs, the catalog for different vagrant boxes (boxes without the set of tools for testing) is [here](https://atlas.hashicorp.com/boxes/).
We recommend the use of the ```puphpet/debian75-x64``` as it is a minimum installation of the debian 7 system (We will use this box for the examples).

After finding the the best vagrant box, the only thing needed is the name of the vagrant box which is on the following format ```$Name_who_made_it/$Name_of_distribution```.
The next thing is add it to the base boxes directory of vagrant. An example is as follows: 

```sh
$ vagrant box add puphpet/debian75-x64
```

Next is to create a folder were all the shared files between the guest machine and the host machine will share files, and also to save important information to access using ```vagrant ssh``` to that specific vagrant box.
Here is an example on the terminal

```sh
$ mkdir linux_performance
$ cd linux_performance
$ vagrant init puphpet/debian75-x64
```
Last, is time to start a box, if anything goes wrong, the vagrant manager will try to fix it (Only the problems related to folder sharing and so on) but if the box does not start as expected, it might means that the box does not suit your needs.

This is the last command to execute:

```sh
$ vagrant up
```

### Setting up the GNU Linux Performance Analysis box
####Tools to be installed
(The amount of tools is not limited an might be increased on the future)
Repositories on GITHUB
* [powertop](https://github.com/fenrus75/powertop/tree/master)
* [fio](https://github.com/axboe/fio) 
* [ltp](https://github.com/linux-test-project/ltp)

#####Attention
All the following instructions are executed on the box if is not specified to do so.

####Recommendation
Save all the files on the shared folder in order to keep the box as small as possible. Also we recommend the use of the scripts contained on the project (automake installation on the future). We provide a brief guide to install the tools manually if required.

####Powertop and Fio
Clone the repository and run the following commands:
```sh
$ ./configure
$ sudo make
$ sudo make install
```
Further instructions are available on the powertop and fio README file.

####LTP
#####Requirements
* ```bison```
* ```byacc```
* ```flex```
* ```automake```

#####Instructions
Clone the repository, and on the folder, run the followings commands:
```sh
$ sudo make autotools
$ sudo ./configure
$ sudo make
$ sudo make install
```
####Setting up the last "stable" Linux Kernel on the box (Recommended instructions)
#####For deeper instructions to set the Linux kernel, please refer to the README.build_kernel.md file.

Clone the repository on the /usr/src/ directory
```sh
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
```
Now run the following commands to compile the kernel
```sh
$ sudo make oldconfig
$ sudo make
$ sudo make modules_install
$ sudo make headers_install
$ sudo make install
$ exit
```
Now, outside of the box shell, run the following command
```sh
$ vagrant reload
```
If a "fail to mount shared folder" error pop ups, that means that vagrant-vguest plug-in is not installed. Install it and run the following command
```sh
$ vagrant vguest --do rebuild
```

###Package the GNU Linux Performance Analysis box
In order to use this box as a base box, you need it to package it. To do it, run the following command
```sh
$ vagrant vagrant package --output &Any_name
```
###Use the GNU Linux Performance Analysis box
When yo run the command ```vagrant init```, is a must to include the full path to the box, run the following command to create a virtual machine (You need to create a new folder to save the Vagrantfile"
```sh
$ vagrant init $PathToBox
$ vagrant up
```

###References
[Vagrant](https://www.vagrantup.com/) - Virtual machine manager