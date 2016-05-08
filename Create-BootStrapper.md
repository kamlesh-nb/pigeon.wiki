This C++ source will act as an entry point to you application.


```c++
#include <http_server.h>
#include <settings.h>
#include <http_handlers.h>
#include <http_filters.h>
#include "../include/hello.h"

using namespace pigeon;

class app
{
public:
    app(){};
    ~app(){};

    /*register all your api handlers here in the below function*/
    void register_handlers(){

        http_handlers::instance()->add("/api/hello", new hello());

    }

    /*register all your api handlers here in the below function*/
    void register_filters(){
        
        http_filters::instance()->add("intercept", new interceptor());
        
    }

    void run(){

        http_server _server;
        register_handlers();
        register_filters();
        _server.start();

    }
};

int main() {
    app a;
    a.run();
    return 0;
}
```