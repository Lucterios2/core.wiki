# Fast installation

## For Windows (7 and more)
Open and launch the PowerShell script:  

    https://raw.githubusercontent.com/Lucterios2/core/master/utils/install.ps1

--- TO DO ---

## For Unix/Linux/Mac OS X
Open a shell prompt and launch:  

    curl -s https://raw.githubusercontent.com/Lucterios2/core/master/utils/install.sh | bash -s --

or   

    wget -O - https://raw.githubusercontent.com/Lucterios2/core/master/utils/install.sh | bash -s --

# Manual installation
## Perquisite

### For Windows (7 and more)
--- TO DO ---

### For Mac OS X (10.7 and more)

    sudo brew install libxml2 libxslt

For python 2:  

    sudo easy_install pip

For python 3 (better):  

    sudo brew install python3
    sudo pip3 install --upgrade pip

### For Linux (debian like)

    sudo apt-get install -y libxml2-dev libxslt-dev libjpeg-dev libfreetype6 libfreetype6-dev zlib1g-dev

For python 2:  

    sudo apt-get install -y python-pip python-dev
    sudo apt-get install -y python-tk python-imaging

For python 3 (better):  

    sudo apt-get install -y python3-pip python3-dev
    sudo apt-get install -y python3-tk python3-imaging

### For Linux (RPM like)
For python 2 only:  

    sudo yum install -y python-devel libxml2-devel libxslt-devel libjpeg-devel

For RHEL or CentOS:  

    sudo easy_install pip

Other RPM Linux:  

    sudo yum install -y python-pip libfreetype6 libfreetype6-devel
    sudo yum install -y tkinter

## Install with pip
After requisite, open a console window and use with pip command (root access needed for Linux or Mac):  

    pip install --extra-index-url http://pypi.lucterios.org/simple --trusted-host pypi.lucterios.org -U lucterios-standard
