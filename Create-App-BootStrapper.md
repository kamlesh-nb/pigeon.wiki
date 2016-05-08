This C++ source will act as an entry point to you application.


```c++
#include <http_server.h>
#include <settings.h>
#include <http_handlers.h>
#include <http_filters.h>
#include "hello.h"
#include "file_upload_handler.h"
#include "request_interceptor.h"

using namespace pigeon;

class app
{
public:
    app(){};
    ~app(){};

    /*register all the api handlers here in the below function*/
    void register_handlers(){

        http_handlers::instance()->add("/api/hello", new hello());
        http_handlers::instance()->add("/api/fileupload", new file_upload_handler());

    }

    /*register all the http filters here in the below function*/
    void register_filters(){
        
        http_filters::instance()->add("intercept", new request_interceptor());
        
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