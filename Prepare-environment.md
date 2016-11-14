# TCP
The Transmission Control Protocol should be supported your operation system. Usually you don't have to worry about TCP.

# vsomeip
This is short manual to build vsomeip on Ubuntu 14.04. For more details see vsomeip documentations.

```Shell
sudo apt-get install libboost-system1.55-dev libboost-thread1.55-dev libboost-log1.55-dev
git clone https://github.com/GENIVI/vsomeip.git
cd vsomeip
mkdir build
cd build
cmake ..
make
```
In order to build of documentation:

```Shell
sudo apt-get install asciidoc source-highlight doxygen graphviz
make doc
```
# CommonAPI
This is short manual to build CommonAPI on Ubuntu 14.04. For more details see CommonAPI documentations.