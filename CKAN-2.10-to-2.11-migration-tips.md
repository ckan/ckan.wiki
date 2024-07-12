:construction: **Work in Progress** :construction: 

This is an ongoing effort to document common issues when upgrading extensions from CKAN 2.10 to CKAN 2.11. Feel free to add new items as long as they are not too specific to your particular extension.


# Plugins

...

# Tests

## Plugins not loaded in certain tests

[#7638](https://github.com/ckan/ckan/pull/7638) introduced changes to make sure that the loaded plugins on each test were consistent and predictable. Tests should not rely on the list of plugins defined in `ckan.plugins` in the `test.ini` file, but rather us the `with_plugins` fixture alongside `@pytest.mark.ckan_config("ckan.plugins", "your_plugin_1 your_plugin_2")`, eg:

```python
@pytest.mark.usefixtures("with_plugins", "clean_db")
@pytest.mark.ckan_config("ckan.plugins", "pages")
class TestPages():

    def test_create_page(self, app):
        pass
``` 


## Authentication when using the test client

Functional tests that use the test client (`app` fixture) used to use `environ_overrides={'Authorization': token}` or the even older version `environ_overrides={"REMOTE_USER": user["name"]}`. Starting from 2.11, the Authorization header should be passed as a header, just as a regular request. So calls like this:

```python
env = {"Authorization": token}
app.get("/dataset/new", extra_environ=env)

env = {"REMOTE_USER": user["name"]}
app.get("/dataset/new", extra_environ=env)
```

Need to be updated to this:

```python
headers = {"Authorization": token}
app.get("/dataset/new", headers=headers)
```

This form was already supported in CKAN 2.10. Extensions needing to support older CKAN version can consolidate all requests in a helper function and check the version to use one variant or the other:

```python
  def _get_dataset_new_page(app, env):                                                                                                                                                                                                                          
      if ckantoolkit.check_ckan_version(min_version="2.10.0"):                                                                                                                                                                                                                       
          return app.get(url="/dataset/new", headers=env)                                                                                                                                                                                                                  
      else:                                                                                                                                                                                                                                                                          
          return app.get(url="/dataset/new", extra_environ=env)   
```

More context on this: [#7439](https://github.com/ckan/ckan/issues/7439), [#7440](https://github.com/ckan/ckan/pull/7440)

## Authentication not working (403 errors) - remove `with_request_context`

In addition to the changes above, most tests should remove the `with_request_context` fixture, as it interferes with the login logic. This fixtures should be removed and only be used when we really need a request context present (eg to generate a url with `url_for`) but we are outside a request. Basically whenever Flask / Werkzeug will complain with:

    RuntimeError: Working outside of application context.

or: 
 
    werkzeug.routing.BuildError

