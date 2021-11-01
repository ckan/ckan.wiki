# Source Install CKAN on OS X 11.6

## 1. [Optional] Build out conda distribution

Other flavours of python 3 probably work though at the time of writing 3.10 suffers from a [pg-config error](https://stackoverflow.com/questions/11618898/pg-config-executable-not-found)

```
conda create -n python-3-6-8
conda activate python-3-6-8
conda config --set channel_priority false
conda install python=3.6.8
```
