# Download Lucterios

## perquisite for Windows (7 and more)
--- TO DO ---

## perquisite for Mac OS X (10.7 and more)
`sudo brew install libxml2 libxslt`

For python 2:  
`sudo easy_install pip`

For python 3 (better):  
`sudo brew install python3`  
`sudo pip3 install --upgrade pip`

## perquisite for Linux (debian like)
`sudo apt-get install -y libxml2-dev libxslt-dev libjpeg-dev libfreetype6 libfreetype6-dev zlib1g-dev`

For python 2:  
`sudo apt-get install -y python-pip python-dev`

For python 3 (better):  
`sudo apt-get install -y python3-pip python3-dev`

## perquisite for Linux (RPM like)
For python 2 only:  
`sudo yum install -y python-devel libxml2-devel libxslt-devel libjpeg-devel`  
For RHEL or CentOS:  
`sudo easy_install pip`  
Other RPM Linux:  
`sudo yum install -y python-pip libfreetype6 libfreetype6-devel`

## Install with pip
After requisite, open a console window and use with pip command (root access needed for Linux or Mac):  
`pip install --extra-index-url http://v2.lucterios.org/simple --trusted-host v2.lucterios.org -U lucterios-standard`

## update with Lucterios admin tools
`export extra_url="http://v2.lucterios.org/simple"`  
`lucterios_admin.py update`

# Instance creation
In order to create a new instance, you need to use lucterios_admin.py.   
This tool should be in your path after having the core and first dependencies installed.

## minimal instance creation:
`lucterios_admin.py add -n myInstance -i /path/to/my/new/instance`

this will create an instance named "myInstance" on directory "/path/to/my/new/instance" using "standard" application configuration base and sqlite as datastore.

## available options:

    Usage:
        lucterios_admin.py <check|installed|listing|refresh_all|update>
        lucterios_admin.py <add|archive|clear|delete|modif|read|refresh|restore> [option]
    
    Options:   
      --version:                          show program's version number and exit
      -h, --help:                         show this help message and exit
      -n NAME, --name=NAME:               Instance name
      -p APPLI, --appli=APPLI:            Instance application
      -d DATABASE, --database=DATABASE:   Database configuration 'sqlite', 'MySQL:...' or 'PostGreSQL:...'
      -m MODULE, --module=MODULE:         Modules to add (comma separator) 
      -e EXTRA, --extra=EXTRA:            extra parameters (<name>=value,...)
      -f FILENAME, --file=FILENAME:       file name for restor or archive
      -i INSTANCE_PATH, --instance_path=INSTANCE_PATH: 
                                          Directory of instance storage