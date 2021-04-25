If you want to build a custom function, they need be compiled and published. Therefore an up-to-date installation of Docker and `faas-cli` are required.

Take a look at the [OpenFaaS instructions](https://docs.openfaas.com/cli/templates/) on how to create a function.

Since we are working with a different platform as a target, those functions need to be cross-compiled for ARM based devices like the Raspberry Pi. After doing so, we can deploy the function to the device. The compiled function is pushed to a docker registry after successful compilation. Make sure to set the correct prefix for the image in `<function>.yml`, otherwise pushing to the registry fails.

Initially, we need to setup the utilities to do cross-compilation:
```sh
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

Afterwards we can publish a function using the provided rake task
```sh
rake publish[<function>]
```
or a by using `faas-cli` directly
```sh
cd ./functions
faas-cli publish -f <function>.yml --platforms linux/arm64
```
