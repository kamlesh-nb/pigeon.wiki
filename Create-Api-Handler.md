####Api handlers can be created by inhereting the http_handler_base class

###hello.h

```c++
#include <http_context.h>
#include <http_handler_base.h>

using namespace pigeon;

class hello : public http_handler_base
{
public:

	void get(http_context*);
	void post(http_context*);
	void put(http_context*);
	void del(http_context*);
	
	hello();
	~hello();
	
};

```
###hello.cpp

```c++
#include "hello.h"
#include <string>

hello::hello(){}
hello::~hello(){}

void hello::get(http_context* context){
	std::string msg;
	msg += "{ \"message\": \"Hello World!!\" }"; 
	context->request->create_response(msg, context->response, HttpStatus::OK);
}

void hello::post(http_context* context){

}

void hello::put(http_context* context){

}

void hello::del(http_context* context){

}
```

####All the Web Api functions can be implemented as required. 