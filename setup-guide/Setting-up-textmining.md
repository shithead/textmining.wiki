[**HOME**](Home) > [**TEXTMINING SETUP GUIDE**](Setting-up-textmining)

Setting up textmining is a # step process:

1. [Installing](#step1)
    1. [Requirements](#step1a)
2. [Configurating](#step2)
    1. [Application](#step2a)
    2. [Web Server](#step2b)
3. [Using](#step3)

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

    $ cpan \`cat requirements.txt\`

<a name="step2" />
## Step2 Configurating

<a name="step2a" />
## Step2a Configurating Application

<a name="step2b" />
## Step2a Configurating Web Server

<a name="step3" />
## Step3 Using

