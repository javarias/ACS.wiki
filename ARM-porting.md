1. Tool chain configuration
```
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.20.0.tar.bz2
tar jxvf crosstool-ng-1.20.0.tar.bz2
cd crosstool-ng-1.20.0/
./configure --prefix=/opt/
```
1. Compile TAO (cross chain)
1. Compile ACS (cross chain, only C++)
1. Deployment in the ARM
1. Linux RT (or vanilla low latency)
1. Driver CAN over linux kernel
1. Build amb Manager to be used in user space
1. Simulate device using arduino (only at CAN level)