:construction: **Work in Progress** :construction: 

This is an ongoing effort to document common issues when upgrading extensions from CKAN 2.9 to CKAN 2.10. Feel free to add new items as long as they are not too specific to your particular extension.


# Plugins

## IPackageController hooks renamed

All methods from `IPackagController` and `IResourceController` were renamed to include the entity name in order to avoid clashes between the two interfaces, eg `IPackageController.before_create()` -> `IPackageController.before_dataset_create()` and `IResourceController.before_create()` -> `IResourceController.before_resource_create()` (full list of renamed hooks in [#6501](https://github.com/ckan/ckan/pull/6501)).

If your CKAN extension just targets one CKAN version just rename the hooks on your plugins so they get call again, eg change this:

```python
class MyPlugin():

    p.implements(p.IPackageController)

    def after_create(self, context, data_dict):
        # Do whatever
```

to this:
```python

class MyPlugin():

    p.implements(p.IPackageController)

    def after_dataset_create(self, context, data_dict):
        # Do whatever
```

If your extension targets multiple CKAN versions you can just add both hooks to the plugin class and the relevant one will get called on each CKAN version, eg:

```python
class MyPlugin():

    p.implements(p.IResourceController)

    # CKAN < 2.10
    def after_create(self, context, data_dict):
        return self.after_resource_create(context, data_dict)

    # CKAN >= 2.10
    def after_resource_create(self, context, data_dict):
        # Do whatever
```

## No builtin functions as validators

If you are using a custom dataset schema, you might several failures similar to this one:

```
E           TypeError: str cannot be used as validator because it is not a user-defined function
```

On CKAN 2.10 you can no longer use built-in Python functions like `str()`, `bool()` or the old `unicode()` as field validators.
The most common cause for this is using `unicode` as a validator for one or more of your fields, for instance if using ckanext-scheming:

```json
    {
      "field_name": "my_custom_field",
      "label": "My custom field",
      "validators": "ignore_missing unicode",
    }
```
You just need to replace it with the core validator `unicode_safe`:

```json
    {
      "field_name": "my_custom_field",
      "label": "My custom field",
      "validators": "ignore_missing unicode_safe",
    }
```

If you are not using ckanext-scheming and are extending the dataset schema directly with [`IDatasetForm`](http://docs.ckan.org/en/latest/extensions/plugin-interfaces.html#ckan.plugins.interfaces.IDatasetForm) you will have to import the validator with `toolkit.get_validator()` as usual, eg:

```python

class MyPlugin():

   def create_package_schema(self):
       ignore_missing = tk.get_validator("ignore_missing")                                                                                                                                                                                                                                
       unicode_safe = tk.get_validator("unicode_safe")
       schema = default_create_package_schema()
       schema["my_custom_field"] = [ignore_missing unicode_safe]
       return schema

```

_Note_: `unicode_safe` was introduced in CKAN 2.8. If you need to use it on a previous CKAN version you can import it from the [ckantoolkit](https://github.com/ckan/ckantoolkit) package (using at least version 0.0.7)


## Activity creation trigger

When migrating activities to it's own extension, we changed the trigger for when the activity is created. Starting CKAN 2.10, activities are created using signals **after** a successful execution of actions (including chaining actions).

This means that a logic in CKAN 2.9 doing the following will no longer work under CKAN 2.10:

```python
@toolkit.chained_action
def package_create(up_func, context, data_dict):
    result = up_func(context, data_dict)
    _custom_method_handling_package_activity(result["id"]) # This will raise Activity not found
    return result
```

In order to access to the activity it will be necessary to refactor the logic to use `signal` as well. Also, the new plugin should be loaded **after** activity in the `ckan.plugins` option so it can be executed first.

As stated in the documentation: 

> all signal handlers are executed in undefined order and do not modify any data.

So any workflow that depends on an activity being created will need to take into consideration that previous workflows that depended on sequential execution like `package -> activity -> custom_code_that_depends_on_activity` will need a specific refactor according to each case. 

```python
# ckan.plugins = ... activity example_extension ...

def custom_method_handling_package_activity(sender, **kwargs):
    data_dict = kwargs.get("result")
    _custom_method_handling_package_activity(data_dict["id"])

class ExampleExtension(plugins.SingletonPlugin):
    plugins.implements(plugins.ISignal)
    
       def get_signal_subscriptions(self):
        return {
            plugins.toolkit.signals.action_succeeded: [
                {
                    "receiver": custom_method_handling_package_activity,
                    "sender": "package_create",
                }
            ]
        }
``` 

# Authorization

CKAN 2.10 introduces `flask-login` for our authorization layer. Please consider visiting the [package documentation](https://flask-login.readthedocs.io/en/latest/) to get familiar with it's objects and interface.

## AnonymousUser

When dealing with anonymous users CKAN 2.10 introduced the new AnonymousUser object. This will cause the content of `auth_user_obj` to change from None to AnonymousUser when checking for anonymous users.

From:
```python
# using package_show as example
def package_show(context, data_dict):
    if context.get("auth_user_obj") is not None:
        return {"success": True}
    return {"success": False, "msg": "You must be signed in to view this page"}
```
To:
```python
def package_show(context, data_dict):
    # from ckan.model import AnonymousUser
    if not isinstance(context["auth_user_obj"], AnonymousUser):
        return {"success": True}
    return {"success": False, "msg": "You must be signed in to view this page"}
```
Or:
```python
def package_show(context, data_dict):
    user = context["auth_user_obj"]
    if user and not user.is_anonymous:
        return {"success": True}
    return {"success": False, "msg": "You must be signed in to view this page"}
```
Or:
```python
def package_show(context, data_dict):
    user = context["auth_user_obj"]
    if user and user.is_authenticated:
        return {"success": True}
    return {"success": False, "msg": "You must be signed in to view this page"}
```

See [https://flask-login.readthedocs.io/en/latest/#your-user-class](https://flask-login.readthedocs.io/en/latest/#your-user-class) for reference.

# Models

## `User.py`

CKAN 2.10 only allows 1 email to be registered in the system. Therefore the call `User.by_email()` now returns `.first()` instead of `.all()`. All calls expecting a list should be modified. Example:

From:
```python 
    user = model.User.by_email('test@example.com')[0]
```
To:
```python
    user = model.User.by_email('test@example.com')
```
To keep compatibility for `2.9` and `2.10`:
```python
    user = model.User.by_email('test@example.com')
    if user and isinstance(user, list):
        user = user[0]
```

In addition, a [database migration](https://github.com/ckan/ckan/blob/master/ckan/migration/versions/102_ff13667243ed_create_conditinal_index_on_user.py) will be run to ensure there are not 2 active users with the same email in the system. Make sure that this is the case in your database or any `ckan db init` command will fail with: `(psycopg2.errors.UniqueViolation) could not create unique index "idx_only_one_active_email"`


## Activity model imports

If your plugin imports the Activity model class you will get this error:

    AttributeError: module 'ckan.model' has no attribute 'Activity'

Activities were moved to a separate plugin in []() so you need to update the import path:

```python
from ckanext.activity.model import Activity
```

Or if you need to maintain compatibility with CKAN<=2.9:

```python
try:
    from ckanext.activity.model import Activity
except ImportError:
    from ckan.model import Activity
```

# Frontend and templates

## CSRF input field

Starting from CKAN 2.10 all forms submitted from the UI need to include the CSRF token. To include them, just add the following helper call to your form templates:

```jinja2
<form class="dataset-form form-horizontal" method="post" enctype="multipart/form-data">
     {{ h.csrf_input() }}

```

If your extension needs to support older CKAN versions, use the following:

```jinja2
<form class="dataset-form form-horizontal" method="post" enctype="multipart/form-data">
     {{ h.csrf_input() if 'csrf_input' in h }}

```

## CSRF and JavaScript

Forms that are submitted via JavaScript modules also need to submit the CSRF token, here’s an example of how to append it to an existing form:
```js
  // Get the csrf value from the page meta tag
  var csrf_value = $('meta[name=_csrf_token]').attr('content')
  // Create the hidden input
  var hidden_csrf_input = $('<input name="_csrf_token" type="hidden" value="'+csrf_value+'">')
  // Insert the hidden input at the beginning of the form
  hidden_csrf_input.prependTo(form)
```

API calls performed from JavaScript modules from the UI (which use cookie-based authentication) should also include the token, in this case in the `X-CSRFToken` header. CKAN Modules using the builtin [client](https://docs.ckan.org/en/2.9/contributing/frontend/index.html?#client) to perform API calls will have the header added automatically. If you are performing API calls directly from a UI module you will need to add the header yourself.


## Bootstrap 5 data attributes


CKAN 2.10 ships with Bootstrap 5 by default. The custom HTML data attributes used by the Bootstrap JS components (eg modal dialogs, popups, etc) are now prefixed with `data-bs-` instead of just `data-`, so you need to update those to trigger the actions:

```diff
diff --git a/ckanext/harvest/templates/source/new_source_form.html b/ckanext/harvest/templates/source/new_source_form.html
index 6ea495a4..eda3e201 100644
--- a/ckanext/harvest/templates/source/new_source_form.html
+++ b/ckanext/harvest/templates/source/new_source_form.html
@@ -37,7 +37,7 @@
         <label class="radio">
           <input type="radio" name="source_type" value="{{ harvester['name'] }}" {{ "checked " if checked }} data-module="harvest-type-change">
           {{ harvester['title'] }}
-          <i class="fa fa-question-circle icon-question-sign muted" title="{{ harvester['description'] }}" data-toggle="tooltip"></i>
+          <i class="fa fa-question-circle icon-question-sign muted" title="{{ harvester['description'] }}" data-bs-toggle="tooltip"></i>
         </label>
       {% endfor %}
     </div>
```

If your plugin needs to support different Bootstrap / CKAN versions you can just add both versions of the data attributes and the other one will be ignored:

```diff
diff --git a/ckanext/harvest/templates/source/new_source_form.html b/ckanext/harvest/templates/source/new_source_form.html
index 6ea495a4..eda3e201 100644
--- a/ckanext/harvest/templates/source/new_source_form.html
+++ b/ckanext/harvest/templates/source/new_source_form.html
@@ -37,7 +37,7 @@
         <label class="radio">
           <input type="radio" name="source_type" value="{{ harvester['name'] }}" {{ "checked " if checked }} data-module="harvest-type-change">
           {{ harvester['title'] }}
-          <i class="fa fa-question-circle icon-question-sign muted" title="{{ harvester['description'] }}" data-toggle="tooltip"></i>
+          <i class="fa fa-question-circle icon-question-sign muted" title="{{ harvester['description'] }}" data-bs-toggle="tooltip" data-toggle="tooltip"></i>
         </label>
       {% endfor %}
     </div>
```


# Tests

## Test classes setup methods not firing or firing in wrong order

On pytest 7.x (CKAN 2.10), test classes `setup()` methods (inherited from nose) are not fired or fired before the provided fixtures (thus bypassing db cleaning, etc). It's unclear if this is a regression in pytest or expected behaviour (https://github.com/pytest-dev/pytest/discussions/10005) but in any case it's a good idea to migrate to the recommended pytest way of using fixtures for this.

For instance:

```python
@pytest.mark.usefixtures("clean_db", "clean_index")
class TestSomeSearch:

    def setup(self):

       factories.Dataset()
       factories.Dataset()

    def test_search():

       assert call_action("package_search", q="*:*")["count"] == 2
```

Can be migrated to:

```python
@pytest.fixture
def some_search_fixtures():
   factories.Dataset()
   factories.Dataset()


@pytest.mark.usefixtures("clean_db", "clean_index", "some_search_fixtures")
class TestSomeSearch:

    def test_search():

       assert call_action("package_search", q="*:*")["count"] == 2
```

Methods to be run at the end of the test (`teardown()` in nose) should be run after yielding on the fixture:

```python
@pytest.fixture
def some_search_fixtures():
   # Anything here will be run before running the test
   factories.Dataset()
   factories.Dataset()
   yield
   # Anything here will be run after running the test
   helpers.clean_db()
```

If you need to share references of the created objects in a fixture across tests you can do:

```python
@pytest.fixture
def some_search_fixtures():
   return {
       "dataset1": factories.Dataset(),
       "dataset2": factories.Dataset()
   }
   # Or just return locals()


@pytest.mark.usefixtures("clean_db", "clean_index")
class TestSomeSearch:

    def test_search(some_search_fixtures):

       assert call_action("package_search", q="*:*")["results"][0]["title"] == some_search_fixtures["dataset1"]["title"]
```

## Requests with the test client and CSRF failures

To avoid triggering CSRF protection failures when sending POST data using the `app` test fixture, make sure to authenticate
via the `Authorization` header with a valid token rather than using the old `REMOTE_USER` + user name variant. So turn this:


```python
# CKAN < 2.10
def test_send_some_data(app):
   user = factories.User()
   env = {"REMOTE_USER": user["name"]}

   app.post(url, data=data, environ_overrides=env)

```
To this:

```python
# CKAN >= 2.10
def test_send_some_data(app):
   user = factories.UserWithToken()
   env = {"Authorization": user["token"]}

   app.post(url, data, environ_overrides=env)
```

If your extension needs to support multiple CKAN versions, you can use a fixture like the following:


```python
import ckantoolkit


@pytest.fixture
def sysadmin_env():
    try:
        from ckantoolkit.tests.factories import SysadminWithToken
        user = SysadminWithToken()
        return {'Authorization': user['token']}
    except ImportError:
        # ckan <= 2.9
        from ckantoolkit.tests.factories import Sysadmin
        user = Sysadmin()
        return {"REMOTE_USER": user["name"].encode("ascii")}

def test_send_some_data(app, user_env):

   app.post(url, data, environ_overrides=sysadmin_env)

```

### mock library imports

This is a Python 3.9 support issue, but is more likely to surface on recent CKAN versions:

```
Traceback:
/usr/local/lib/python3.9/importlib/__init__.py:127: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
ckanext/scheming/tests/test_helpers.py:3: in <module>
    from mock import patch, Mock
E   ModuleNotFoundError: No module named 'mock'

```
You just need to update your `mock` imports to:

```python
from unittest.mock import patch, Mock
```
If you need to support multiple Python / CKAN versions you can use:

```python
try:
    from unittest.mock import patch, Mock
except ImportError:
    from mock import patch, Mock
```


