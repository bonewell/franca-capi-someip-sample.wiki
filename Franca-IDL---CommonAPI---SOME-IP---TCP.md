This document is brief description how to use Franca IDL, CommonAPI, SOME/IP and TCP technologies to develop your application.

# Franca IDL
Franca Interface Definition Language (Franca IDL) is a formally defined, text-based interface description language.
You can generate source code according with your defined interfaces on Franca IDL using specific tools for your programming language. Your manually written source code doesn't need to know about internal details. Simply you  use the high-level wrappers.

See more details:
* [Wikipedia](https://en.wikipedia.org/wiki/Franca_IDL)
* [GitHub](https://github.com/franca/franca)

# CommonAPI
IPC Common API is a C++ abstraction framework for Interprocess Communication (IPC). It is supposed to be neutral to IPC implementations and therefore can be used with any kind of IPC mechanism if a middleware specific IPC Common API binding is provided. Franca IDL is used to definition of your interfaces.

CommonAPI consist of two parts:
* [Tools for generation C++ source code](https://github.com/GENIVI/capicxx-core-tools)
* [C++ Runtime library](https://github.com/GENIVI/capicxx-core-runtime)

You have to use the equal versions of tools and library.

# SOME/IP

# TCP