# Franca IDL

* Prepare descriptions of your interfaces. For example: [Interface of ML](https://github.com/bonewell/franca-capi-someip-sample/blob/master/fidl/ML.fidl)

* Prepare descriptions of your interfaces for using with SOME/IP. For example: [Deploy rules of ML](https://github.com/bonewell/franca-capi-someip-sample/blob/master/fidl/ML.fdepl)

Deploy rules should import deploy specification of CommonAPI-SomeIP.
```Java
import "platform:/plugin/org.genivi.commonapi.someip/deployment/CommonAPI-SOMEIP_deployment_spec.fdepl"
```
and should import corresponding file
```Java
import "ML.fidl"
```
