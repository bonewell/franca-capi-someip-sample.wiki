# TCP
The Transmission Control Protocol should be supported your operation system. Usually you don't have to worry about TCP.

# boost
Install on Ubuntu 16.04
```Shell
sudo apt install libboost-all-dev
```
Install on Ubuntu 14.04
```Shell
sudo apt-get install libboost-system1.55-dev libboost-thread1.55-dev libboost-log1.55-dev
```

Build for QNX 6.6

1. Update [QNX 6.6 SDP](FAQ#2-how-update-qnx-66-sdp)
2. Download [Boost](https://netix.dl.sourceforge.net/project/boost/boost/1.55.0/boost_1_55_0.tar.gz)

```Shell
tar -xvf boost_1_55_0.tar.gz
cd boost_1_55_0
. <QNX_SDP>/qnx660-env.sh
./bootstrap.sh
./b2 install link=shared toolset=qcc cxxflags="-Vgcc_ntox86_gpp" target-os=qnxnto --prefix=${QNX_TARGET}/usr
```

# vsomeip
This is short manual to build vsomeip on Ubuntu 14.04. For more details see vsomeip documentations.
```Shell
git clone https://github.com/GENIVI/vsomeip.git
cd vsomeip
git checkout -b release/2.5.0 2.5.0
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=. ..
make
make install
```

In order to build of documentation:
```Shell
sudo apt-get install asciidoc source-highlight doxygen graphviz
make doc
```

# CommonAPI
This is short manual to build CommonAPI on Ubuntu 14.04. For more details see CommonAPI documentations.

Build of C++ runtime labrary
```Shell
git clone https://github.com/GENIVI/capicxx-core-runtime.git
cd capicxx-core-runtime
git checkout -b release/3.1.10 3.1.10
mkdir build
cd build
cmake ..
make
```

In order to build of documentation:
```Shell
make doc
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

Generator is located in `capicxx-core-tools/org.genivi.commonapi.core.cli.product/target/products`

In order to build of documentation:
```Shell
cd capicxx-core-tools/docx
make ug_html spec_html
```

The documentation is located in `capicxx-core-tools/doc`

# CommonAPI-SomeIP
This is short manual to build CommonAPI-SomeIP on Ubuntu 14.04. For more details see CommonAPI-SomeIP documentations.

Build of C++ runtime labrary
```Shell
git clone https://github.com/GENIVI/capicxx-someip-runtime.git
cd capicxx-someip-runtime
git checkout -b release/3.1.10 3.1.10
mkdir build
cd build
cmake ..
make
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


Generator is located in `capicxx-someip-tools/org.genivi.commonapi.someip.cli.product/target/products`

In order to build of documentation:
```Shell
cd capicxx-someip-tools/docx
make ug_html
```

The documentation is located in `capicxx-someip-tools/doc`

# Franca IDL
You don't need anything for this :)

# Next step
* [Develop application](Develop-application)