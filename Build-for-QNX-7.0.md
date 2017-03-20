# Prepare environment
```Shell
source <QNX_SDP>/qnxsdp-env.sh
```

# Boost
Download [Boost](https://netcologne.dl.sourceforge.net/project/boost/boost/1.55.0/boost_1_55_0.tar.gz)
```Shell
tar -xvf boost_1_55_0.tar.gz
cd boost_1_55_0
./bootstrap.sh
./b2 install link=static toolset=qcc cxxflags="-Vgcc_ntox86_gpp" target-os=qnxnto --prefix=${QNX_TARGET}/usr
```

# vsomeip
```Shell
git clone https://github.com/bonewell/vsomeip.git
cd vsomeip
git checkout -b release/qnx700/2.5.2
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=<path_franca-capi-someip-sample>/qnx_7.0.0_linux_x86.cmake -DCMAKE_INSTALL_PREFIX=. ..
make
make install
```