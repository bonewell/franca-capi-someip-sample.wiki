# CommonAPI
The main concept is CommonAPI address which has format `<domain>:<interface>:<instance>`

Usually you will use domain and instance to invoke creating proxy or stub. Interface is defined by generator, for example see `src-gen/v1/ford/rnd/ML.hpp` in build directory [sample](https://github.com/bonewell/franca-capi-someip-sample)

When you invoke proxy or stub CommonAPI loads your shared library according configuration file [commonapi.ini](https://github.com/bonewell/franca-capi-someip-sample/blob/master/config/commonapi.ini)
```INI
[proxy]
local:ford.rnd.ML:v1_0:ford.rnd.ML=libML.so
```

In order to CommonAPI loads libraries of vsomeip you have to add into [commonapi.ini](https://github.com/bonewell/franca-capi-someip-sample/blob/master/config/commonapi.ini) next lines:
```INI
[default]
binding=someip
```

# vsomeip
In order to your applications work on TCP you have to prepare proper deployment files (*.fdepl) See [specification](https://github.com/GENIVI/capicxx-someip-tools/blob/master/org.genivi.commonapi.someip/deployment/CommonAPI-SOMEIP_deployment_spec.fdepl) for SOME/IP.
For example [ML.fdepl](https://github.com/bonewell/franca-capi-someip-sample/blob/master/fidl/ML.fdepl):
```Java
method sayHello {
    SomeIpMethodID = 32000
    SomeIpReliable = true
}
```

Also you have to provide configure files for service and client sides.

Example for service side is [vsomeip-service.json](https://github.com/bonewell/franca-capi-someip-sample/blob/master/config/vsomeip-service.json)
```JSON
"services" :
[
    {
        "service" : "0x1234",
        "instance" : "0x5678",
        "reliable" : { "port" : "31000", "enable-magic-cookies" : "false" }
    }
],
```

Example for client side is [vsomeip-client.json](https://github.com/bonewell/franca-capi-someip-sample/blob/master/config/vsomeip-client.json)
```JSON
"clients" :
[
    {
        "service" : "0x1234",
        "instance" : "0x5678"
    }
],
```

Use service discovery for simple configuration:
```JSON
"service-discovery" :
{
    "enable" : "true"
}
```
By default service discovery uses 224.0.0.0 range of IP addresses. So you have to set up route on your both hosts with command like:
```Shell
sudo route add -net 224.0.0.0/4 dev eth0
```

# Run
In order to your applications be able to find all libraries you have to set up `LD_LIBRARY_PATH` variable.
Full list libraries:
* libCommonAPI.so
* libCommonAPI-SomeIP.so
* libvsomeip.so
* libvsomeip-sd.so
* libvsomeip-cfg.so
* your shared libraries (libML.so for [sample](https://github.com/bonewell/franca-capi-someip-sample))

In order to your application will be recognized by vsomeip you have to set up name
```Shell
export VSOMEIP_APPLICATION_NAME=service-sample
```

In order to your application will be properly configured you have to specify configuration files:
```Shell
export VSOMEIP_CONFIGURATION=../config/vsomeip-service.json
export COMMONAPI_CONFIG=../config/commonapi.ini
```

Now you can run your applications. It is good to use vsomeip daemon for routing.
* run vsomeipd
* run service
* run client on another host

You might look at simple scripts for a better understanding:
* [vsomeipd.sh](https://github.com/bonewell/franca-capi-someip-sample/blob/master/scripts/vsomeipd.sh)
* [service.sh](https://github.com/bonewell/franca-capi-someip-sample/blob/master/scripts/service.sh)
* [client.sh](https://github.com/bonewell/franca-capi-someip-sample/blob/master/scripts/client.sh)

In order to build and run [sample](https://github.com/bonewell/franca-capi-someip-sample) see [README.md](https://github.com/bonewell/franca-capi-someip-sample/blob/master/README.md)

I hope this article is useful and understandable :)

# Next steps
* [Build for QNX 6.6](wiki/Build-for-QNX-6.6)
* [FAQ](wiki/FAQ)
