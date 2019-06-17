# Fast installation

## For Windows (7 and more)
Launch the PowerShell 2.0 (or more) commands:  

    Import-Module BitsTransfer
    Start-BitsTransfer -Source 'https://raw.githubusercontent.com/Lucterios2/setup/master/install.ps1'
    powershell.exe -ExecutionPolicy Bypass -File .\install.ps1 "lucterios_standard" "Lucterios"

## For Unix/Linux
Open a shell prompt and launch:  

    curl -s https://raw.githubusercontent.com/Lucterios2/setup/master/install.sh --output install.sh
    bash install.sh -p "lucterios_standard" -n "Lucterios"

or   

    wget https://raw.githubusercontent.com/Lucterios2/setup/master/install.sh
    bash install.sh -p "lucterios_standard" -n "Lucterios"

## For Mac OS X
Open a shell prompt and launch:  

    curl -s https://raw.githubusercontent.com/Lucterios2/setup/master/install_mac.sh --output install_mac.sh
    bash install_mac.sh -p "lucterios_standard" -n "Lucterios"

or   

    wget https://raw.githubusercontent.com/Lucterios2/setup/master/install_mac.sh
    bash install_mac.sh -p "lucterios_standard" -n "Lucterios"

# Manual installation
## Perquisite

### For Windows (7 and more)
Download and install Python (3.7 recommended):   
Windows 64 bits: https://www.python.org/ftp/python/3.7.3/python-3.7.3-amd64.exe

Change PATH environment variable:

    PATH="%PATH%;c:\Python37;c:\Python37\Scripts"  

Download lxml (http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml):  
Windows 64 bits: lxml‑4.3.4‑cp37‑cp37m‑win_amd64.whl
and install with command:  

    easy_install lxml‑4.3.4‑cp37‑cp37m‑win_amd64.whl

### For Mac OS X (10.7 and more)

    sudo brew install libxml2 libxslt

For python 2:  

    sudo easy_install pip

For python 3 (better):  

    sudo brew install python3
    sudo pip3 install --upgrade pip

### For Linux (debian like)

    sudo apt-get install -y libxml2-dev libxslt-dev libjpeg-dev libfreetype6 libfreetype6-dev zlib1g-dev
    sudo apt-get install -y python3-pip python3-dev
    sudo apt-get install -y python3-tk python3-imaging

### For Linux (RPM like)
For RHEL or CentOS:  

    sudo easy_install pip

Other RPM Linux:  

    sudo yum install -y python-pip libfreetype6 libfreetype6-devel
    sudo yum install -y tkinter

## Install with pip
After requisite, open a console window and use with pip command (root access needed for Linux or Mac):  

    pip install -U lucterios-standard
