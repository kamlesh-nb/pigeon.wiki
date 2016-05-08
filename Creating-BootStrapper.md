 `#include <http_server.h>
`#include <settings.h>`
`#include <http_handlers.h>`
`#include "../include/hello.h"`


`#include "../include/poll_list_handler.h"`
`#include "../include/poll_handler.h"`
`#include "../include/opinion_handler.h"`

`using namespace pigeon;`

`class app`
`{`
`public:`


	`app(){};`
	`~app(){};`

	`void register_handlers(){`

		`http_handlers::instance()->add("/api/hello", new hello());`
		`http_handlers::instance()->add("/api/poll", new poll_handler());`
		`http_handlers::instance()->add("/api/polllist", new poll_list_handler());`
		`http_handlers::instance()->add("/api/opinion", new opinion_handler());`
	`}`

	`void register_filters(){`

	`}`

	`void run(){`

		`http_server _server;`
		`register_handlers();`
		`register_filters();`
		`_server.start();`

	`}		`
`};`

 


`int main() {`
	`app a;`
	`a.run();`
	 
	`return 0;`
`}`
```