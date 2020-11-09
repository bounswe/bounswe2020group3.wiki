# Installation

## For Windows

1. Go to the official MySQL download page for the installer. (https://dev.mysql.com/downloads/installer/)
2. Download the Web installer
<img src="https://github.com/bounswe/bounswe2020group3/blob/master/document_images/mysql_download.png" width="600">

3. Choose developer default set up.
<img src="https://github.com/bounswe/bounswe2020group3/blob/master/document_images/mysql_download_2.png" width="600">

4. Finish the installation.

## For Mac

* Follow the instructions on the official page: https://dev.mysql.com/doc/mysql-osx-excerpt/5.7/en/osx-installation-pkg.html

# Creating Local Database

1. Open MySQL Workbench and execute the following query:

```
CREATE DATABASE localproject;
USE localproject;
CREATE USER 'djangouser'@'%' IDENTIFIED WITH mysql_native_password BY 'CMPE451group3';
GRANT ALL ON localproject.* TO 'djangouser'@'%';
FLUSH PRIVILEGES;
```

2. From navigations choose the options file and make sure that port number is 3306. (This is just to have one code that applies to all our local databases, this port will be specified in settings.py)

<img src="https://github.com/bounswe/bounswe2020group3/blob/master/document_images/workbench.png" width="600">

# Connecting to the Database with Django

* Only the settings.py database part is changed

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'localproject',
        'USER': 'djangouser',
        'PASSWORD': 'CMPE451group3',
        'HOST': 'localhost',
        'PORT': '3306',
    }        
}
```