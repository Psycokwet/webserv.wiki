# Directive List
## listen
    Syntax: listen address[:port] [default_server]; listen port [default_server];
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
    Context: 	http, server, location, if in location

## server_name

    Syntax: 	server_name name ...;
    Default: 	server_name "";
    Context: 	server

## index

    Syntax: 	index file ...;
    Default: 	index index.html;
    Context: 	http, server, location
    