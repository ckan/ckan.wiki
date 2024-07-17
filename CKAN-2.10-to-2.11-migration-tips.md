:construction: **Work in Progress** :construction: 

This is an ongoing effort to document common issues when upgrading extensions from CKAN 2.10 to CKAN 2.11. Feel free to add new items as long as they are not too specific to your particular extension.


# Plugins

## Table object 'xx' is not bound to an Engine or Connection.

All plugins should avoid defining and creating tables directly, on startup or via CLI command, and instead:

1. [Define their models using shared metadata](https://docs.ckan.org/en/2.11/extensions/best-practices.html#declare-models-using-shared-metadata), i.e. use `toolkit.BaseModel` to extend their models.
2. [Use alembic migrations](https://docs.ckan.org/en/2.11/extensions/best-practices.html#declare-models-using-shared-metadata) and `ckan db upgrade -p {plugin_name}` to generate their db tables
3. Use the `migrate_db_for` fixture to set up the tables in the tests:

    ```python
    @pytest.fixture
    def clean_db(reset_db, migrate_db_for):
        reset_db()
        migrate_db_for("pages")
    ```

    And in your tests:

    ```python
    @pytest.mark.usefixtures("with_plugins", "clean_db")
    @pytest.mark.ckan_config("ckan.plugins", "pages")
    class TestPages():
    ```

The following commits show examples of this migration:

* https://github.com/ckan/ckanext-pages/commit/e1c66000af928efd5a5c9c9ecdb4e2c65cd1ba66
* https://github.com/ckan/ckanext-showcase/commit/881e9284a2feaa61004eebc7337e7f07f44fe946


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

You generally want the `with_plugins` fixture to be the first one loaded, to make sure other fixtures that rely on plugins being loaded work as expected. For instance consider the following fixture:

```python
@pytest.fixture
def clean_db(reset_db, migrate_db_for):
    reset_db()
    migrate_db_for("pages")
```

If we load the `clean_db` fixture first (`@pytest.mark.usefixtures("clean_db", "with_plugins")`) we will get an error:

```
    def _resolve_alembic_config(plugin: str):                                                                                             
        if plugin:                                                                                                                        
            plugin_obj = p.get_plugin(plugin)                                                                                             
            if plugin_obj is None:                                                                                                        
                error_shout(u"Plugin '{}' cannot be loaded.".format(plugin))                                                              
>               raise click.Abort()                                                                                                       
E               click.exceptions.Abort  
```

To avoid it, just load the `with_plugins` fixture first (`@pytest.mark.usefixtures("with_plugins", "clean_db")`)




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

## 'MyPlugin' object has no attribute 'name'

```
>   plugin_lookup = {pf.name: pf for pf in self.extensions()}
E   AttributeError: 'TestIPipePlugin' object has no attribute 'name'
```

If you define a plugin that inherits from `plugins.SingletonPlugin` and define an `__init__()` method make sure you call the parent method too, e.g.:

```python
    def __init__(self, *args, **kwargs):
        self.calls = []
```
Update to:
```python
    def __init__(self, *args, **kwargs):
        super().__init(*args, **kwargs)
        self.calls = []
```







