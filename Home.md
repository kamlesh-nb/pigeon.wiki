Welcome to the pigeon wiki!

#### Getting Started

Follow below steps for building the pigeon.

#### Dependencies

It is expected that all the headers that are required from the below libraries are installed on the machine.

* libuv
* http_parser
* zlib
* rapidjson


#### Building Pigeon on Linux

At the moment, it is only possible to build and use Pigeon on Linux. Below commands can be used to build and install the library on linux machine. It will create libpigeon.a static library and copy to /usr/local/lib & headers would be copied to /usr/local/include/pigeon

```shell
./build.sh
make install
```

[Next](https://github.com/kamlesh-bambarde/pigeon/wiki/1.-Create-Pigeon-App)