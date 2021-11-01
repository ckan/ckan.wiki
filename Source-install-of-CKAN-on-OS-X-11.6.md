# Source Install CKAN on OS X 11.6

## 1. [Optional] Build out conda distribution

Other flavours of python 3 probably work though at the time of writing 3.10 suffers from a [pg-config error](https://stackoverflow.com/questions/11618898/pg-config-executable-not-found)

```bash
$ conda create -n python-3-6-8
$ conda activate python-3-6-8
$ conda config --set channel_priority false
$ conda install python=3.6.8
```

## 2. Make new venv

```bash
$ python -m venv ckan
$ source ckan/bin/activate
```

## 3. Install required services (postgres, redis, solr, tomcat)

```bash
$ brew update 
$ brew install postgresql
$ brew install redis
$ brew install solr
$ brew install tomcat
```

## 4. Start postgresql and initialise databases

```
$ brew install postgresql