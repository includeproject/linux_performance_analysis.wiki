#How to start testing your patches with LPA platform

##System requirements
* A GNU/Linux Operative system (*Check recommendations)
* 64 bit processor architecture
* At least 4GB of free RAM space
* 10 GB of free disk space
* You will need internet access most of the time

####\* Recommended systems
* Fedora 19 or higher
* Debian 7 wheezy or higher
* Centos 6 or higher

#### Packages and dependencies
* git
* openssh
* Linux headers

> Note: The platform has not be tested in other systems that the recommended so please let us know if the platform works succesfuly in other operative systems like ubuntu or any other, also if there are bugs on the platform check the [contact](contact.url) information.

##Prepare the environment

First of all you need to download third party but open source software. Click on the next link addresses.

#### Software

* [Virtualbox](https://www.virtualbox.org/) 
* [Vagrant](https://www.vagrant.com)

Check out the wiki documentation for more information about how to install and configure your virtual environment.

## Download and add the test sandbox
Download the latest stable box from our [ftp server](ftp://189.202.224.242/pub).

Put your box in a static directory, for example, if you saved your box in  /opt/boxes/ and you have downloaded the stable 0.3 version, add your new box to the vagrant list with the next command.

```sh
$ vagrant box add /opt/boxes/linux_performance_0.3-stable.box --name lpa/v0.3
```

Once you have the box added, you can check it with
```sh
$ vagrant box list
```

## Downloading LPA source

Download the source code from
```sh
$ git clone https://github.com/includeproject/linux_performance_analysis.git
```

Now go to the server scripts directory
```sh
$ cd linux_performance_analysis/web_scripts/server/scripts
```
You will see the next shell scripts
```
.
├── apply_patch.sh
├── execute_command.sh
├── kernel_from_scratch.sh
├── recompile_kernel.sh
├── sandbox.sh
├── shell_monitor.sh
└── start_job.sh
```

## Update to the latest kernel
The shell scripts provided download the mainline kernel tree and compile it into a virtual machine for you. If you have already add the box to the vagrant box list, you are ready to run the ```kernel_from_scratch.sh``` script. This shell scripts needs an obligatory argument, it needs an existent path where the virtual environment is going to deploy.
```sh
$ mkdir -p ~/virtual_environment
# chmod 755 ~/virtual_environment
$ ./kernel_from_scratch.sh ~/virtual_environment/
```
This will take more than an hour, depends of your processor, since the scripts creates the virtual environment, downloads the latest kernel source and recompile it for you in a virtual machine.

## Testing your code
You are able to send series of patches, but this patches must be in the same directory. Remember that they need to be for the source in mainline, otherwise they could fail.

In order to test your patches, you should run the next commands
```sh
$ apply_patch.sh vagrant_directory local_patch_directory [- powertop | -ltp=< math | kernel | network >]
```