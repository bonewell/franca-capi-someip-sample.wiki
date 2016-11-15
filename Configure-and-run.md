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
