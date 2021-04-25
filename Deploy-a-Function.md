Using `faas-cli` we can deploy a function to an OpenFaaS instance. One can choose between pre-built functions and custom ones.

## Using pre-built functions

For all functions in the repository, the images have already been built and published using the provided `.yml` file. These functions can be used without any additional configuration.

## Using custom function

Take a look at the [Wiki page on how to publish a custom function](https://github.com/doetlingerlukas/rpi-serverless/wiki/Build-a-Function).

## Deploying a function

The function can be deployed using the provided rake task
```sh
rake deploy[<function>, <IP or URL>]
```
or a by using `faas-cli` directly
```sh
cd ./functions
faas-cli deploy -f <function>.yml --gateway http://<IP or URL>:8080
```

The function can be invoked using the `faas-cli`:
```sh
echo "<request>" | faas-cli invoke addition --gateway http://<IP or URL>:8080
```