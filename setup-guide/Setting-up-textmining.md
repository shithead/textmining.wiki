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
    ...

Say textmining where found the course XML data and the target directory
for the release.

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

[built-in_web_server]: http:/mojolico.us/perldoc/Mojolicious/Guides/Cookbook#Built-in-web-server
[hypnotoad]: http://mojolicio.us/perldoc/Mojolicious/Guides/Cookbook#Hypnotoad
[mojo_cookbook]: http:/mojolico.us/perldoc/Mojolicious/Guides/Cookbook

