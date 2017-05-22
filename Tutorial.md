A step by step tutorial for example at [examples/jplaceholder](https://github.com/grofers/go-codon/tree/master/examples/jplaceholder).

Please go through [this explanation](https://github.com/grofers/go-codon/wiki/Codon:-REST-Workflow-Framework) of various steps involved before reading this tutorial.

# Bootstrapping
Navigate to your project folder inside `GOPATH` and run:
```sh
codon init
```

# Setting up Upstream Services
In this example we will be hitting fake API called [JSON Placeholder](https://jsonplaceholder.typicode.com/). You can find the swagger specification of this API [here](https://github.com/grofers/go-codon/blob/master/examples/jplaceholder/spec/clients/jplaceholder.yml). Place this file at `spec/clients/jplaceholder.yml`.

You will notice that all response definitions are set to `#/definitions/ObjectResponse`. This is done because complex response structures are not supported yet but generic objects are. Once the support is added, this will no longer be needed.

Next we would need to define an instance of this service in `config.yml` file. The result would look like [this](https://github.com/grofers/go-codon/blob/master/examples/jplaceholder/config.yml):
```yaml
endpoints:
  jplaceholder:
    scheme: https
    host: jsonplaceholder.typicode.com
    client: jplaceholder
```
This will define a service with name as `Jplaceholder` and using the client library `jplaceholder` generated from `jplaceholder.yml`. `scheme` and `host` define the upstream url where this service resides. You can define multiple services using the same client library.

# Designing your APIs
Swagger specification of the REST API being served is to be defined at [`spec/server/main.yml`](https://github.com/grofers/go-codon/blob/master/examples/jplaceholder/spec/server/main.yml).

