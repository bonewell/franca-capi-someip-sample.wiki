This document is brief description how to use Franca IDL, CommonAPI, SOME/IP and TCP technologies to develop your application.

# Franca IDL
Franca Interface Definition Language (Franca IDL) is a formally defined, text-based interface description language.
You can generate source code according with your defined interfaces on Franca IDL using specific tools for your programming language. Your manually written source code doesn't need to know about internal details. Simply you  use the high-level wrappers.

Franca IDL has two types of files to definition interfaces.
* Franca IDL file (*.fidl) describes a interface according a domain logic.
* Franca deployment file (*.fdepl) describes specific implementation rules.

See more details:
* [Wikipedia](https://en.wikipedia.org/wiki/Franca_IDL)
* [GitHub](https://github.com/franca/franca)

# CommonAPI
IPC Common API is a C++ abstraction framework for Interprocess Communication (IPC). It is supposed to be neutral to IPC implementations and therefore can be used with any kind of IPC mechanism if a middleware specific IPC Common API binding is provided. Franca IDL is used to definition of your interfaces (*.fidl files).

CommonAPI consist of two parts:
* [Tools for generation C++ source code](https://github.com/GENIVI/capicxx-core-tools)
* [C++ Runtime library](https://github.com/GENIVI/capicxx-core-runtime)

You have to use the equal versions of tools and library.

# SOME/IP
SOME/IP is an automotive middleware solution that can be used for control messages. It was designed from beginning on to fit devices of different sizes and different operating systems perfectly.

See more details:
* [Official web-site](http://some-ip.com/)

The GENIVI Alliance has implementation of SOME/IP protocol so you don't need to worry about low-level details of the protocol. It is named vsomeip.

See more details:
* [vsomeip](https://github.com/GENIVI/vsomeip)

The GENIVI Alliance has implementation of the layer to bind CommonAPI and vsomeip. It is named CommonAPI-SomeIP.
Franca IDL is used to definition of SOME/IP rules for your interfaces (*.fdepl files).

CommonAPI-SomeIP consist of two parts:
* [Tools for generation C++ source code](https://github.com/GENIVI/capicxx-someip-tools)
* [C++ Runtime library](https://github.com/GENIVI/capicxx-someip-runtime)

You have to use the equal versions of tools and library. You have to use the equal versions of CommonAPI and CommonAPI-SomeIP.

# TCP
The Transmission Control Protocol (TCP) is one of the main protocols of the Internet protocol suite. It is used by vsomeip for communication between hosts.

See more details:
* [Wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)

# Prepare environment

## TCP
The Transmission Control Protocol should be supported your operation system. Usually you don't have to worry about TCP.

## vsomeip
This is short manual to build vsomeip on Ubuntu 14.04. For more details see vsomeip documentations.
```Shell
sudo apt-get install libboost-system1.55-dev libboost-thread1.55-dev libboost-log1.55-dev
git clone https://github.com/GENIVI/vsomeip.git
```