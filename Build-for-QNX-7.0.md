# Prepare environment
```Shell
source <QNX_SDP>/qnxsdp-env.sh
```

# Boost
Download [Boost](https://netcologne.dl.sourceforge.net/project/boost/boost/1.63.0/boost_1_63_0.tar.gz)
```Shell
tar -xvf boost_1_63_0.tar.gz
cd boost_1_63_0
./bootstrap.sh
./b2 install link=static toolset=qcc cxxflags="-Vgcc_ntox86_gpp" target-os=qnxnto --prefix=${QNX_TARGET}/usr
```