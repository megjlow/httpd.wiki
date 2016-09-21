#httpd

Simple webserver for the Adafruit Feather Huzzah/NodeMCU and the Adafruit Wiced boards.

http://www2.warwick.ac.uk/fac/sci/wmg/about/outreach/tilesfortales/

##Creating an instance of the server
Include the header file Httpd.h 

    #include <Httpd.h>

Add any [Callbacks](https://github.com/megjlow/httpd/wiki/Callbacks) you require 

Create a ServerSocket, in this example on port 80

    httpd::sockets::ServerSocket* server = new httpd::sockets::ServerSocket(80);

Pass the ServerSocket to the httpd server

    Httpd* h = new Httpd(server);

In the sketch loop method call the handleClient method

    void loop() {
        h->handleClient();
    }