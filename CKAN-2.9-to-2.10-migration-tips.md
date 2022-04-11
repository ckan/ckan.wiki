:construction: Work in Progress :construction: 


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

### No builtin functions as valiadators

### mock library imports

### Bootstrap 5 data attributes