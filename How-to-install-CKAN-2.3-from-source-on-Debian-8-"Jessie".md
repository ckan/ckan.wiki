# How to install CKAN 2.3 from source on Debian 8 "Jessie"

This manual are based in the CKAN official installation manual: [http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)

We use the Debian 8 system with the minimum installation options. Without user interface and no web server.

## 1. Install the required packages
`sudo apt-get install python-dev postgresql libpq-dev python-pip python-virtualenv git-core solr-jetty`

> It is not necessary install the openjdk-6-jdk package because the debian 8 came with the openjdk-7-jdk pre installed and it runs the solr server with success.

## 2. Install CKAN into a Python virtual environment

Create a Python virtual environment (virtualenv) to install CKAN into, and activate it. In the following command line text you have to substitute the 'username' with the name of your user that will run the CKAN application:

`sudo mkdir -p /usr/lib/ckan/default`

`sudo chown username /usr/lib/ckan/default`

`virtualenv --no-site-packages /usr/lib/ckan/default`

`. /usr/lib/ckan/default/bin/activate`

The final command above activates your virtualenv. The virtualenv has to remain active for the rest of the installation and deployment process, or commands will fail. You can tell when the virtualenv is active because its name appears in front of your shell prompt, something like this:

`(default) $ _`

For example, if you logout and login again, or if you close your terminal window and open it again, your virtualenv will no longer be activated. You can always reactivate the virtualenv with this command:

`. /usr/lib/ckan/default/bin/activate`

Install the CKAN source code into your virtualenv. To install the latest stable release of CKAN (CKAN 2.5.2), run:

`pip install -e 'git+https://github.com/ckan/ckan.git@ckan-2.5.2#egg=ckan'`

We test the installation with the 2.5.2 version. If you want to install another version just change the ckan version in the previous command line text.

If you’re installing CKAN for development, you may want to install the latest development version (the most recent commit on the master branch of the CKAN git repository). In that case, run this command instead:

`pip install -e 'git+https://github.com/ckan/ckan.git#egg=ckan'`

Just remember the this version may contain bugs.

Install the Python modules that CKAN requires into your virtualenv:

`pip install -r /usr/lib/ckan/default/src/ckan/requirements.txt`

Deactivate and reactivate your virtualenv, to make sure you’re using the virtualenv’s copies of commands like paster rather than any system-wide installed copies:

`deactivate`

`. /usr/lib/ckan/default/bin/activate`
