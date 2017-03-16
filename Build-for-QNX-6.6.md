# 1. Update QNX SDP 6.6
In order to update see [Update QNX SDP 6.6](FAQ#2-how-update-qnx-66-sdp)

# 2. Prepare environment
```Shell
source <QNX_SDP>/qnx660-env.sh
```

# 3. Boost
 Download [Boost](https://netix.dl.sourceforge.net/project/boost/boost/1.55.0/boost_1_55_0.tar.gz)

```Shell
tar -xvf boost_1_55_0.tar.gz
cd boost_1_55_0
./bootstrap.sh
./b2 install link=shared toolset=qcc cxxflags="-Vgcc_ntox86_gpp" target-os=qnxnto --prefix=${QNX_TARGET}/usr
```