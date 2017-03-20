# Update QNX SDP 6.6
In order to update see [Update QNX SDP 6.6](FAQ#2-how-update-qnx-66-sdp)

# Prepare environment
```Shell
source <QNX_SDP>/qnx660-env.sh
```

# Boost
 Download [Boost](https://netix.dl.sourceforge.net/project/boost/boost/1.55.0/boost_1_55_0.tar.gz)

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
git checkout -b release/qnx660/2.5.2
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=<path_franca-capi-someip-sample>/qnx_6.6.0_linux_x86.cmake -DCMAKE_INSTALL_PREFIX=. ..
make
make install
```

# CommonAPI
Build of C++ runtime labrary
```Shell
git clone https://github.com/GENIVI/capicxx-core-runtime.git
cd capicxx-core-runtime
git checkout -b release/3.1.10 3.1.10.1
git apply <path_franca-capi-someip-sample>/capicxx-core-runtime.patch
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=<path_franca-capi-someip-sample>/qnx_6.6.0_linux_x86.cmake -DCMAKE_INSTALL_PREFIX=. ..
make
make install
```

Build of tools for generation C++ source code
```Shell
sudo apt-get install maven
git clone https://github.com/GENIVI/capicxx-core-tools.git
cd capicxx-core-tools
git checkout -b release/3.1.10 3.1.10.2
cd org.genivi.commonapi.core.releng
mvn -Dtarget.id=org.genivi.commonapi.core.target clean verify
```

# CommonAPI-SomeIP
Build of C++ runtime labrary
```Shell
git clone https://github.com/GENIVI/capicxx-someip-runtime.git
cd capicxx-someip-runtime
git checkout -b release/3.1.10 3.1.10.4
git apply <path_franca-capi-someip-sample>/capicxx-someip-runtime.patch
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=<path_franca-capi-someip-sample>/qnx_6.6.0_linux_x86.cmake -DCMAKE_INSTALL_PREFIX=. ..
make
make install
```

Build of tools for generation C++ source code
```Shell
sudo apt-get install maven
git clone https://github.com/GENIVI/capicxx-someip-tools.git
cd capicxx-someip-tools
git checkout -b release/3.1.10 3.1.10
cd org.genivi.commonapi.someip.releng
mvn clean verify -DCOREPATH=</full/path/to>/capicxx-core-tools -Dtarget.id=org.genivi.commonapi.someip.target
```

# Franca IDL
You don't need anything for this :)

# Next steps
* [FAQ](FAQ)