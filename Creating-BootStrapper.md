```c++
#include <http_server.h>
#include <settings.h>
#include <http_handlers.h>
#include "../include/hello.h"

using namespace pigeon;

class app
{
public:


	app(){};
	~app(){};

	void register_handlers(){

		http_handlers::instance()->add("/api/hello", new hello());
		
	}

	void register_filters(){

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