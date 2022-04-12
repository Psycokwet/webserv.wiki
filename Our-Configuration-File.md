# Our Directive List
Difference between ours and Nginx Directives:
- No http context
- Have new directives: `method, cgi, cgi-pass`
- Simpler in Syntax

## listen
    Syntax:listen address[:port] [default_server]; listen port [default_server];
    Default: listen *:80 | *:8000;
    Context: server

Sets the address and port for IP on which the server will accept requests. Both address and port, or only address or only port can be specified. An address may also be a hostname, for example:

    listen 127.0.0.1:8000;
    listen 127.0.0.1;
    listen 8000;
    listen *:8000;
    listen localhost:8000;

IPv6 addresses are specified in square brackets:

    listen [::]:8000;
    listen [::1];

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
    Syntax: 	location [ = | ~ | ~* | ^~ ] uri { ... }
                location @name { ... }
    Default: 	—
    Context: 	server, location

## error_page 

    Syntax: 	error_page code ... [=[response]] uri;
    Default: 	—
    Context: 	server, location, if in location

Example:
* `error_page 404             /404.html;`
* `error_page 500 502 503 504 /50x.html;`

## client_max_body_size
    Syntax: 	client_max_body_size size;
    Default: 	client_max_body_size 1m;
    Context: 	server, location
Sets the maximum allowed size of the client request body. If the size in a request exceeds the configured value, the 413 (Request Entity Too Large) error is returned to the client. Please be aware that browsers cannot correctly display this error. Setting size to 0 disables checking of client request body size. 

## cgi
    Syntax: 	
    Default: 	
    Context: 	server, location  

## cgi_pass 
    Syntax: 	
    Default: 	
    Context: 	server, location 

## method

    Syntax: 	method name;
    Default: 	method GET;
    Context: 	server, location 
    