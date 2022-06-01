:construction: **Work in Progress** :construction: 

This is an ongoing effort to document common issues when upgrading extensions from CKAN 2.9 to CKAN 2.10. Feel free to add new items as long as they are not too specific to your particular extension.


## Plugins

### IPackageController hooks renamed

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

### No builtin functions as validators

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

### Activity model imports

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


## Tests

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

## Frontend

### Bootstrap 5 data attributes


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
