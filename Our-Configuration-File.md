# Our Directive List
Difference between ours and Nginx Directives:
- No http context
- Have new directives: `method, cgi, cgi-pass`
- Simpler in Syntax

## listen
    Syntax:listen address[:port] [default_server]; listen port [default_server];
    Default: listen *:80;
    Context: server

Sets the address and port for IP on which the server will accept requests. Both address and port, or only address or only port can be specified. An address may also be a hostname, for example:

    listen 127.0.0.1:8000;
    listen 127.0.0.1;
    listen 8000;
    listen *:8000;
    listen localhost:8000;

Don't support: IPv6 addresses (which are specified in square brackets: listen [::]:8000; listen [::1];)
- Port needs to be larger than 1024 (the socket API bind() to a port less than 1024, such as 80 , need root access), [Ref](https://stackoverflow.com/questions/18480201/ubuntu-nginx-emerg-bind-to-0-0-0-080-failed-13-permission-denied)

## root

    Syntax: 	root path;
    Default: 	root html;
    Context: 	server, location, if in location

## server_name

    Syntax: 	server_name name ...;
    Default: 	server_name "";
    Context: 	server

## index

    Syntax: 	index file ...;
    Default: 	index index.html;
    Context: 	server, location

## autoindex

    Syntax: 	autoindex on | off;
    Default: 	autoindex off;
    Context: 	server, location

## location 
    Syntax: 	location uri { ... }
                location @name { ... }
    Default: 	—
    Context: 	server

## error_page 

    Syntax: 	error_page code ... uri;
    Default: 	—
    Context: 	server, location

Example:
* `error_page 404             /404.html;`
* `error_page 500 502 503 504 /50x.html;`

## client_max_body_size
    Syntax: 	client_max_body_size size;
    Default: 	client_max_body_size 1m;
    Context: 	server, location
File upload size in Nginx is limited to 1MB by default, which is the lowest limit for some platforms, particularly for sites that permit their users to upload items such as videos and images. In such a case, when a user tries to upload files of 1.5MB or greater than the default value, he will encounter the error: “Nginx 413 Request Entity Too Large”. This “Nginx 413 Request Entity Too Large” error indicates that the webserver is set up to limit large file sizes. Now how will you resolve this issue? In Nginx, we can fix this error by setting the value of the “client_max_body_size” file.
- [Ref](https://linuxhint.com/what-is-client-max-body-size-nginx/)
## cgi
    Syntax: 	cgi abc/xyz/lmn
    Default: 	""
    Context: 	server, location  

## method

    Syntax: 	method name;
    Default: 	method GET;
    Context: 	server, location 
    