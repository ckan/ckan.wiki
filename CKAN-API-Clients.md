A list of tools and libraries for the CKAN API:

## Python

- [ckanapi](https://github.com/open-data/ckanapi): Official client for CKAN core. Simple Python wrapper around the CKAN action API.
  Raises exceptions on errors and works locally (from a plugin) or remote in a very similar way.
  Also supports use with paste.fixture.TestApp for simplified tests (e.g. [ckanext-canada tests](https://github.com/open-data/ckanext-canada/blob/master/ckanext/canada/tests/test_navl_schema.py))

- A [Python function for posting to CKAN's Action API](https://gist.github.com/seanh/4130567),
  call a function to post a Python dict to an Action API function,
  get the response back also as a Python dict.

- A [ckan-api-client](https://github.com/opendatatrentino/ckan-api-client): an improved client for the Ckan API, providing a a low-level client, a high-level client, a synchronization client and it attempts to get work around some common issues with that API

- [ckanclient](https://github.com/okfn/ckanclient): CKAN Python Client - deprecated in favour of ckanapi.
  Supports CKAN's legacy RESTful Model and Search APIs (v1 & v2),
  the legacy elasticsearch DataStore API, basic support for the v3
  Action API, and code for uploading files to CKAN using the
  FileStore API.

## Javascript (Node and Browser)

- [ckan.js](https://github.com/okfn/ckan.js): Javascript client library for CKAN with support for Node and the browser. The library provides full support for accessing both the CKAN Catalog and CKAN DataStore API.

## Ruby

- [Ruby Client](https://github.com/apohllo/ckan)

## PHP

- [Ckan_client-PHP](https://github.com/jeffreybarke/Ckan_client-PHP)
- [PHP CKAN client](https://packagist.org/packages/silex/ckan_client) - from Silex. Uses Guzzle for the HTTP. Packaged using Composer; also on [Github](https://github.com/SilexConsulting/CKAN_PHP). Covers a number of action functions for reading/writing packages, resources, etc. Comes with tests.

## Java

- [Ckan_client-J](https://github.com/okfn/ckanclient-j) (Java client)
- [Jackan](http://opendatatrentino.github.io/jackan) Java client with api v3 support and Apache 2.0 license. Comes with integration tests. 
- [ckan-java-api](https://github.com/mine-k-projects/ckan-java-api) Java Client - Ckan Action API full compatibility  

## Perl

- [net-ckan](https://github.com/lukec/net-ckan) (PERL client)

## Command-line

- [ckanapi](https://github.com/open-data/ckanapi): Official client for CKAN core.
- [dpm](http://github.com/okfn/dpm/):
  data package manager command-line client and Python library.

## OpenRefine (Google Refine)

- [Google Refine CKAN Extension](http://ckan.org/2011/07/05/google-refine-extension-for-ckan/): Google 
  Refine client which allows you to get and push data to and from a CKAN instance using Google Refine.

## R

- [ckanr](https://github.com/ropensci/ckanr): R client for the CKAN API

## Geospatial
 - [QGIS Plugin](https://extensions.ckan.org/extension/qgis-ckan-browser/) to load and display spatial data in CKAN
 - [Terria.js](https://terria.io/): open source framework for web-based geospatial catalogue explorers

## Content Management Systems
 - Wordpress
    - [WP-CKAN](https://extensions.ckan.org/extension/wpckan/)
 - Drupal
    - [GovCMS](https://www.drupal.org/project/govcms_ckan)

## Extract, Transform & Load (ETL) Tools
 - Hitachi Pentaho Kettle
   - [OpenGov Implementation](https://extensions.ckan.org/extension/pentaho-ckan/)
   - [Localdata Fork](https://github.com/localidata/CKAN-Resource-Updater-for-Pentaho-Data-Integration) 
 - Safe FME
   - [OpenGov Implementation](https://github.com/OpenGov-OpenData/CKAN-DataStore-Writer-for-FME-Software)
   - [Australia Open Council Data Implementation](https://github.com/OpenCouncilData/FME-CKAN)