After creating an instance of the server you can attach callback functions to handle the incoming requests. 

The callback function is defined as
    typedef void (*Callback)(HttpContext*);

##Implementation
    void HandleRoot(HttpContext* context) {
    }

##Parameters
RegiserCallback can be called with two or three parameters

    RegisterCallback(char* url, (Callback)CallbackFunction);
    RegisterCallback(char* url, (Callback)CallbackFunction, bool wildcard);

##Examples
h->RegisterCallback("/index.html", (Callback)HandleRoot);
When a request is received which matches the url "/index.html" the callback function will be invoked. When invoked the function will be passed an HttpContext object which is a container for the http request and response. The request has already been parsed and the http method, url, headers, etc are available. The response object is used to set up the request.

    void HandleRoot(HttpContext* context) {
      context->response()->setResponseCode("HTTP/1.1 200 OK");
      HttpHeader* header = new HttpHeader("Content-Type", "text/html; charset=utf-8");
      context->response()->addHeader("Access-Control-Allow-Origin", "*");
      context->response()->addHeader(header);
      context->response()->setBody("<html><head></head><body>It works!</body></html>");
    }

    h->RegisterCallback("/gpio", (Callback)Pin, true);
The third parameter on RegisterCallback specifies whether the url provided should be a wildcard match i.e. in this example any url starting with /gpio will match. ( /gpio1, /gpio2, /gpio1/1, /gpio1/1/1 will all match )