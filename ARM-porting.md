1. Tool chain configuration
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
1. Compile TAO (cross chain)
```bash
source ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs -r
source ACS/armv6-rpi-linux-gnueabi/bash_profile.cross.acs
cd ACS/armv6-rpi-linux-gnueabi/
cp platform_macros.GNU $(ACSROOT)/../TAO/ACE_wrappers/build/linux/include/makeinclude/platform_macros.GNU
cp config.h $(ACSROOT)/../TAO/ACE_wrappers/build/linux/ace/config.h
cp platform_linux_common.GNU $(ACSROOT)/../TAO/ACE_wrappers/include/makeinclude/platform_linux_common.GNU
cp platform_linux.GNU $(ACSROOT)/../TAO/ACE_wrappers/include/makeinclude/platform_linux.GNU
cd $ACE_ROOT/TAO/tao ; make -j4
cd $ACE_ROOT/TAO/orbsvcs; make -j4
cd $ACE_ROOT/TAO/utils; make -j4
```
1. Compile ACS (cross chain, only C++)
1. Deployment in the ARM
1. Linux RT (or vanilla low latency)
1. Driver CAN over linux kernel
1. Build amb Manager to be used in user space
1. Simulate device using arduino (only at CAN level)