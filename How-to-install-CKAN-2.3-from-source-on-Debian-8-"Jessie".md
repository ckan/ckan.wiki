# How to install CKAN 2.3 from source on Debian 8 "Jessie"

This manual are based in the CKAN official installation manual: [http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)

We use the Debian 8 system with the minimum installation options. Without user interface a no web server.

## 1. Install the required packages
`sudo apt-get install python-dev postgresql libpq-dev python-pip python-virtualenv git-core solr-jetty`

> It is not necessary install the openjdk-6-jdk package because the debian 8 came with the openjdk-7-jdk pre installed and it runs the solr server with success.