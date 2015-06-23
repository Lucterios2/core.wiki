Tutorial to install a Lucterios application for production using on Linux Ubuntu server.

# Prerequisit
`apt-get install build-essential python3-dev python3-pip`  
`apt-get install postgresql postgresql-contrib nginx supervisor`  

# Database creation
Using PostgreSql.  
`sudo -u postgres psql -c "CREATE USER $USERNAME;"`  
`sudo -u postgres psql -c "CREATE DATABASE $DBNAME OWNER $USERNAME;"`  
`sudo -u postgres psql -c "ALTER USER $USERNAME WITH ENCRYPTED PASSWORD '$PASSWD';"`  

# Install your application on virtualenv
`pip3 install virtualenv`  
`cd <working_path>`  
`python3 $(which virtualenv) my_env`  
`source my_env/bin/activate`  
`pip install --extra-index-url http://v2.lucterios.org/simple --trusted-host v2.lucterios.org -U lucterios-standard`  
`lucterios_admin.py add -n my_instance -p lucterios.standard -m lucterios.contacts,lucterios.documents -d "postgresql:name=$DBNAME,user=$USERNAME,password=$PASSWD,host=localhost"`  
