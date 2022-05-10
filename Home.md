## References
- [General understanding on OSI model](https://www.youtube.com/watch?v=e4S8zfLdLgQ)
- [How website works - part 1/2](https://www.youtube.com/watch?v=e4S8zfLdLgQ): Frontend, request, response, header, HTTP's methods
- [How website works - part 2/2](https://www.youtube.com/watch?v=FTAPjr7vgxE): web server, backend      


## Testers
- [webserv_tester](https://github.com/acoudert/webserv_tester) by [@acoudert](https://github.com/acoudert)
- [webserv_tester](https://github.com/fredrikalindh/webserv_tester) by [@fredrikalindh](https://github.com/fredrikalindh)

## Configuration File

### What should Config file have inside? (its Directives)
- [Understanding NGINX config file structure](https://www.digitalocean.com/community/tutorials/understanding-the-nginx-configuration-file-structure-and-configuration-contexts)

- workers : ```workers number;```

sets a number of workers thread

- location : ```location [ = | ~ | ~* | ^~ ] uri;```

sets configuration depending on the given uri.

- listen : ```listen address[:port];``` or ```listen port;```

Sets the address and port for IP, or the path for a UNIX-domain socket on which the server will accept requests. Both address and port, or only address or only port can be specified. An address may also be a hostname, for example:

    listen 127.0.0.1:8000;
    listen 127.0.0.1;
    listen 8000;
    listen *:8000;
    listen localhost:8000;

IPv6 addresses (0.7.36) are specified in square brackets:

    listen [::]:8000;
    listen [::1];


- server_name : ```server_name name ...;```

sets names of a virtual server.

- root : ```root path;```

sets the directory for requests.

- auth : ```auth login:password;```

restrict a route to a user.

- error_page : ```error_page code ... uri;```

defines the URI that will be shown for the specified errors.

- upload : ```upload directory;```

defines a directory to upload file.

- autoindex : ```autoindex on | off;``` (default off)

enables or disables the directory listing output.

- index : ```index file ...;```

defines files that will be used as an index.

- cgi : ```cgi extension cgi_path;```

defines a CGI binary that will be executed for the given extension.

- cgi-bin : ```cgi-bin folder_path;``` (default ./cgi-bin)

defines a folder where to search CGI binaries.

### Example of Config file

```
workers 4;

server {
  listen 80;

  root www;
  error_page 404 /my_errors/404.html;

  location / {
    index index.html;
  }
  
  location /data {
    cgi .php php-cgi;
  }

  location = /autoindex/ {
    root www/data;
    autoindex on;
  }
  
  location /my_errors {
    root www/errors;
  }
}
```
### Alphabetical index of directives of Nginx
[List of directives in Nginx's configuration file](http://nginx.org/en/docs/dirindex.html)

### How to deal with several server_names listen to the same port?
http://nginx.org/en/docs/http/request_processing.html

## Socket programming

### One Client connects to One Server:
- [How to Build a simple HTTP server from scratch (using C): One client connects to one server](https://medium.com/from-the-scratch/http-server-what-do-you-need-to-know-to-build-a-simple-http-server-from-scratch-d1ef8945e4fa)
- [Socket programming in C++](https://www.geeksforgeeks.org/socket-programming-cc/)

### Multiple clients connect to One Server:
- part 1 : https://www.youtube.com/watch?v=LtXEMwSG5-8<br>
- part 2 : https://www.youtube.com/watch?v=mStnzIEprH8<br>
- Socket programming using SELECT : https://www.geeksforgeeks.org/socket-programming-in-cc-handling-multiple-clients-on-server-without-multi-threading/

### Understand socket , fd, port, address
- Socket is IP address + port. Port is just a number. Each client has its own socket. If in the same computer (same IP), there are two request to server, host computer will create another port, therefore create another socket to server.

- Difference between socket and port (long but with details and simple): https://stackoverflow.com/questions/25356976/confused-between-ports-and-sockets
- Difference between socket and port (shorter, easier, more practical): https://stackoverflow.com/questions/152457/what-is-the-difference-between-a-port-and-a-socket
- Socket in Operating System (clear explanation): https://www.youtube.com/watch?v=uagKTbohimU
- Port Addressing/ Port number (clear explanation): https://www.youtube.com/watch?v=AroUUkB-lsA&list=PLBlnK6fEyqRgMCUAG0XRw78UA8qnv6jEx&index=11

### Select and non-blocking

[Select](https://www.lowtek.com/sockets/select.html)

[Non-blocking I/O](https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzab6/xnonblock.htm)

## Others

- [Difference between URI and URL](https://www.youtube.com/watch?v=vpYct2npKD8)
- [Difference between APIs | REST | REST APIs](https://youtu.be/FOZtRzY5x8E)
- Web pages, static vs Dynamic, Web Apps: https://www.youtube.com/watch?v=ylbQrYhfa18&ab_channel=TheTechCave
- cgi info https://www.tutorialspoint.com/cplusplus/cpp_web_programming.htm