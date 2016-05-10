Pigeon can handle file uploads as it has built in multipart/form-data parser. The http_handler_base can be inherited for creating File Upload handlers as shown in below code. The pointer to the object of http_request type is exposed via http_context object pointer context, which is passed as an argument to each of the web api functions, has vector of struct form, named forms, which contains the data & file attributes of the uploaded files. Multiple file uploads can  be handled, as shown by the below file upload handler.

**file_upload_handler.h**

```c++
#include "http_handler_base.h"

using namespace pigeon;

class file_upload_handler : public http_handler_base {
public:
    virtual ~file_upload_handler() override;
    virtual void post(http_context *context) override;
};
```
**file_upload_handler.cpp**

```c++
#include "file_upload_handler.h"
#include <settings.h>
#include <fstream>

using namespace std;


file_upload_handler::~file_upload_handler() {
}

void file_upload_handler::post(http_context *context) {

    string response;

        for(auto& frm:context->request->forms){
            ofstream uploaded_file;
            string file_path = settings::file_upload_location;
            file_path += "/";
            file_path += frm.parameters["filename"];
            uploaded_file.open(file_path.c_str(), ios::app);
            if(uploaded_file.fail()){
                response = "Failed to upload!";
                break;
            } else {
                uploaded_file << frm.file_data << endl;
                uploaded_file.flush();
                uploaded_file.close();
            }
        }
        if(response.size() == 0){
            response = "Files uploaded successfully";
        }
        context->request->create_response(response, context->response,
                                                           HttpStatus::OK, false);
}

```

[Next](https://github.com/kamlesh-bambarde/pigeon/wiki/4.-Create-Http-Filter)
