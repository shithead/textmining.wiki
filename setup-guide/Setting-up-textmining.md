[**HOME**](Home) > [**TEXTMINING SETUP GUIDE**](Setting-up-textmining)

Setting up textmining is a # step process:

1. [Installing](#step1)
    1. [Requirements](#step1a)
2. [Configurating](#step2)
    1. [Application](#step2a)
    2. [Web Server](#step2b)
3. [Using](#step3)
[see also](#see_also)

<a name="step1" />
## Step1 Installing

Extract Tarball

    $ tar -xvf textmining-0.1.tar.gz

Perl CPAN

    $ cpan textmining-0.1.tar.gz

<a name="step1a" />
### Step1a Installing Requirements

#### libraries

* libgdbm-dev
* libxslt1-dev
* libxml2-dev

##### Linux 

via Debian Packages:

    $ sudo apt-get install libgdbm-dev libxslt1-dev libxml2-dev

##### FreeBSD

via Portscollection:

    $ cd /usr/ports/textproc/libxslt; make install clean
    $ cd /usr/ports/textproc/libxml2; make install clean
    $ cd /usr/ports/databases/gdbm; make install clean

via Packagesystem:

    $ pkg add libxslt libxml2 gdbm

#### perl modules

* Data::Printer
* Exporter
* File::Basename
* File::Copy::Recursive
* File::Glob
* File::Path
* File::Spec::Functions
* Mojolicious
* Storable
* Text::NSP
* XML::LibXML
* XML::LibXSLT

list is stored in file _requirements.txt_:

    $ cpan `cat requirements.txt`

<a name="step2" />
## Step2 Configurating

<a name="step2a" />
## Step2a Configurating Application

File to edit _textmining.conf_ in the parent directory.

### Minimal Configurating

Filecontent:

    {}

### Recommended Configurating

Filecontent:

    {
    log => {
            path  => 'log/development.log',
            level => 'debug'
    },
    path => {
        data => app->home->rel_dir('data'),
        public => app->home->rel_dir('public/course')
    },
    home  => '/usr/home/PwnyTail/devel/git/textmining',
    mode  => 'development'
    }

Extra configurating parameter is:

    ...
    path => {
        data => app->home->rel_dir('data'),
        public => app->home->rel_dir('public/course')
    },
    home_uri => '/',
    ...

Say textmining where found the course XML _data_ and the target _public_
directory for the release.

### [Hypnotoad][hypnotoad]

Filecontent:

    {
      hypnotoad => {
        listen  => ['https://*:443?cert=/etc/server.crt&key=/etc/server.key'],
        workers => 10
      }
    }

<a name="step2b" />
## Step2a Configurating Web Server

### [Nginx][nginx]
One of the most popular setups these days is Hypnotoad behind an Nginx reverse proxy, which even supports WebSockets in newer versions.

    upstream myapp {
      server 127.0.0.1:8080;
    }
    server {
      listen 80;
      server_name localhost;
      location / {
        proxy_pass http://myapp;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
      }
    }

### [Apache/mod_proxy][mod_proxy]

It is recomended to use Apache2.4.

Another good reverse proxy is Apache with mod_proxy, the configuration looks quite similar to the Nginx one above.

    <VirtualHost *:80>
      ServerName localhost
      <Proxy *>
        Order deny,allow
        Allow from all
      </Proxy>
      ProxyRequests Off
      ProxyPreserveHost On
      ProxyPass / http://localhost:8080/ keepalive=On
      ProxyPassReverse / http://localhost:8080/
      RequestHeader set X-Forwarded-Proto "http"
    </VirtualHost>

### [Apache/CGI][cgi]

It is recomended to use Apache2.4.

CGI is supported out of the box and your Mojolicious application will automatically detect that it is executed as a CGI script. It's use in production environments is discouraged though, because as a result of how CGI works, it is very slow and many web servers are making it exceptionally hard to configure properly.

    ScriptAlias / /home/sri/my_app/script/my_app/

### [Apache/mod_proxy_wstunnel][mod_proxy_wstunnel]

It is recomended to use Apache2.4.

This module requires the service of mod_proxy. It provides support for the tunnelling of web socket connections to a backend websockets server. The connection is automagically upgraded to a websocket connection:

    Upgrade: WebSocket
    Connection: Upgrade
    Proxying requests to websockets server

    ProxyPass /module/ws  ws://domain.tld/module/ws

or

    ProxyPass /module/ws  wss://domain.tld/module/ws

<a name="step3" />
## Step3 Using

### [Bult-in web server][built-in_web_server]

Start Application:

    $ ./script/my_app daemon
    Server available at http://127.0.0.1:3000

### [Hypnotoad][hypnotoad]

Start Application:

    $ hypnotoad script/textmining
    Server available at http://127.0.0.1:8080.

<a name="see_also" />
## see also

[Mojolicious Cookbook][mojo_cookbook]

[nginx]: http://mojolicio.us/perldoc/Mojolicious/Guides/Cookbook#Nginx
[mod_proxy]: http://mojolicio.us/perldoc/Mojolicious/Guides/Cookbook#Apache-mod_proxy
[cgi]: http://mojolicio.us/perldoc/Mojolicious/Guides/Cookbook#Apache-CGI
[mod_proxy_wstunnel]: https://httpd.apache.org/docs/2.4/mod/mod_proxy_wstunnel.html
[built-in_web_server]: http:/mojolico.us/perldoc/Mojolicious/Guides/Cookbook#Built-in-web-server
[hypnotoad]: http://mojolicio.us/perldoc/Mojolicious/Guides/Cookbook#Hypnotoad
[mojo_cookbook]: http:/mojolico.us/perldoc/Mojolicious/Guides/Cookbook

