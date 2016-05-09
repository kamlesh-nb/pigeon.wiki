The App Service can be configured by creating service.json file in the folder where service executable is created.
Following is the explanation for all the attributes of service.json file.

* **service_name** - Name of the app service
* **worker_threads** - Number of worker threads for processing the requests, should be set with integer value.
* **address** & **port** - address & port on which you want app service to listen for requests
* **tcp_no_delay** - Set true to enable Nagle's algorithm
* **use_ssl** - ignore
* **ssl_cert_file** - ignore
* **ssl_key_file** - ignore
* **document_root** - root of the folder which contains the static resources required for the app
* **resource_location** - folder which contains the build files of the app for e.g. index.html, bundle.js bundle.css etc
* **file_upload_location** - set default folder for saving uploaded files.
* **default_page** - set default page for the app as name suggests
* **api_route** - set the api route for the app, in below sample it is set as /api/, it is required to register and load the relevant api handler.
* **db_conn_string** - database connections string
* **log_location** - location of the folder where log file should be created for writing logs
* **request_filters** - names of the http filters for request, filter would be registered with same name in the App BootStrapper
* **response_filters** - names of the http filters for response, filter would be registered with same name in the App BootStrapper
* **enable_cors** - boolean value to indicate is cors headers has to be handled
* **cors_headers** - configure set of cors headers
* **app_settings** - custom app settings

```javascript

{
  "service_name": "test-service",
  "worker_threads": 3,
  "address": "127.0.0.1",
  "port": 8002,
  "tcp_no_delay": true,
  "use_ssl": false,
  "ssl_cert_file": "/home/kamlesh/Documents/re-app/pigen.pem",
  "ssl_key_file": "/home/kamlesh/Documents/re-app/pigen.pem",
  "document_root": "/home/kamlesh/CppProjects/i-think.io/app",
  "resource_location": "/home/kamlesh/CppProjects/i-think.io/app/build",
  "file_upload_location": "/home/kamlesh/reactut/public/uploads",
  "default_page": "index.html",
  "api_route": "/api/",
  "db_conn_string": "localhost:27017",
  "log_location": "/home/kamlesh/Documents/log/service.log",
  "request_filters": ["testreq1", "testreq2", "testreq3"],
  "response_filters": ["testres1", "testres2", "testres3"],
  "enable_cors": false,
  "cors_headers": {
    "Access-Control-Allow-Origin": "http://abc.com",
    "Access-Control-Allow-Methods": "POST, GET, OPTIONS",
    "Access-Control-Allow-Headers": "XYZ",
    "Access-Control-Max-Age": "1728000",
    "Access-Control-Allow-Credentials": "false",
    "Access-Control-Expose-Headers": "none"
  },
  "app_settings": {
    "custom_log_location": "none",
    "backtest_duration": "3"
  }
}

```