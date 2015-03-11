# ACS ARM porting

This effort to port ACS to ARM processors is based on raspberry pi platform <http://www.raspberrypi.org> (rpi). Raspberry Pi B+ model is the model that will be used, this board has a armv6 processor, 512 MB RAM (shared with the video core).

This page will only covers the C++ compilation of the ACS. The java and python parts of the porting are trivial, given the nature of those programming languages.

## Preliminary setup

The porting will be done used a cross compilation in a host computer. **Host** computer is defined as a PC or workstation containing a full ACS installation, it assumed that the host is a x86 or X86_64 computer running Ubuntu 14.04.

In other hand, the **target** platform is the rpi board. The board must have raspbian installed and enough space in the SD card or another USB disk. The installation of ACS binaries for rpi will use up to 1 GB of free space. 

To achieve the cross compilation, it is necessary to install in the host a compiler, able to create ARM ELFs binaries, and the libraries for the target platform. This is what is called the **toolchain**

There is a branch ready to be used in Ubuntu 14.04 <https://github.com/javarias/ACS/tree/armv6-port>, this tutorial might work for other linux platforms, but that has not been tested and there is no guarantee that this procedure will work.

## Detailed steps

* Clone and checkout ACS from the special branch <https://github.com/javarias/ACS/tree/armv6-port>. 
* Build ACS for the host platform using the branch from above, the procedure is similar to what is described in <https://github.com/ACS-Community/ACS/wiki/Repository%20Contents>
*  Once the ACS installation in the host is done, it is necessary to configure the toolchain based on crosstool-ng. Note that the configuration of crosstool-ng must be based according your ARM board. crosstool-ng comes with a raspberry pi (linux raspbian armv6) profile.
```bash
sudo apt-get install gperf texinfo gawk libtool libncurses5-dev
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.20.0.tar.bz2
tar jxvf crosstool-ng-1.20.0.tar.bz2
cd crosstool-ng-1.20.0/
sudo mkdir /opt/crosstools
sudo chown <user> -R crosstools/
sudo chgrp <user> -R crosstools/
./configure --prefix=/opt/crosstools/
make -j4
make install
unset LD_LIBRARY_PATH
export PATH=$PATH:/opt/crosstools/bin
ct-ng menuconfig
ct-ng list-samples
ct-ng armv6-rpi-linux-gnueabi
ct-ng build.4
```
* Build TAO for the target 
```bash
source ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs -r
source ACS/armv6-rpi-linux-gnueabi/bash_profile.cross.acs
mkdir -p $ACSROOT
cd $ACSROOT/
tar -xvzf ~/scm/ACS/ExtProd/PRODUCTS/ACE+TAO-5.8.1.tar.gz
cd $ACSROOT/../TAO/
./bin/create_ace_build linux

cd $ACE_ROOT/
patch -p1 < ~/scm/ACS/ExtProd/PRODUCTS/ACE+TAO_PATCHES/TAO_IDLsuppress_unique_guards_opt.patch
patch -p1 < ~/scm/ACS/ExtProd/PRODUCTS/ACE+TAO_PATCHES/TAOLog.patch
patch -p1 < ~/scm/ACS/ExtProd/PRODUCTS/ACE+TAO_PATCHES/AVtimeout.patch
patch -p1 < ~/scm/ACS/ExtProd/PRODUCTS/ACE+TAO_PATCHES/TAO_IFR_Service_preloaded_CORBA_module.patch
patch -p1 < ~/scm/ACS/ExtProd/PRODUCTS/ACE+TAO_PATCHES/TAO_IFR_Inheritance_problems_workaround.patch

cp platform_macros.GNU $ACSROOT/../TAO/ACE_wrappers/build/linux/include/makeinclude/platform_macros.GNU
cp config.h $ACSROOT/../TAO/ACE_wrappers/build/linux/ace/config.h
cp platform_linux_common.GNU $ACSROOT/../TAO/ACE_wrappers/include/makeinclude/platform_linux_common.GNU
cp platform_linux.GNU $ACSROOT/../TAO/ACE_wrappers/include/makeinclude/platform_linux.GNU

cd $ACE_ROOT/TAO/tao ; make -j4
cd $ACE_ROOT/TAO/orbsvcs; make -j4
cd $ACE_ROOT/TAO/utils; make -j4
```
* Compile ACS (cross chain, only C++)
```
cd 
```
~/scm/ACS
git clean -df
MAKE_ONLY=C++ make
```
* Deployment in the ARM
The results will be in `/alma/armv6-rpi-linux-gnueabi/ACS-2014.4/`. Copy that directory to the SD card directly to `<path_to_mounted_sd_card>/alma/armv6-rpi-linux-gnueabi/ACS-2014.4` to
* Linux RT (or vanilla low latency)
* Driver CAN over linux kernel
* Build amb Manager to be used in user space
* Simulate device using arduino (only at CAN level)