This page should be read alongside the [official migration notes in the changelog](https://docs.ckan.org/en/2.12/changelog.html#migration-notes-2-12).

Check the new _experimental_ guide about [CKAN best coding practices](https://extension-modernization.readthedocs.io/en/latest/). This guide exists as a polygon for reviewing recommendations that will eventually be added to official CKAN documentation if they get support from the community.

Note: this guide contains recommendations from CKAN contributors, not the rules officially approved by the tech team. Certain advice may eventually be considered non-viable: always apprise value of these recommendations for your project before applying them.

## DB

### PackageExtra and GroupExtra models are removed

Right after installing the latest CKAN and dependencies, the portal can be broken
because of using `PackageExtra` or `GroupExtra`. These models were removed. You
need to update all queries that are using them. Note, it's likely that you
won't be able to run DB migrations and check your fixes until you've finished
updating the queries. There are a few standard changes:

* remove join with given models. Extras are now kept inside the `extras` JSONB column of the corresponding model
* filters like `PackageExtra.key == a, PackageExtra.value == b` now become `Package.extras[a].astext == b`
* filters for outer join like `PackageExtra.key.isnot(None)` now becomes `Package.extras.has_key(key_name)`

### `extras` column of package and group

Only strings are allowed as values for extras items. When you see an SQLAlchemy error `new row for relation "package" violates check constraint "package_flat_extras"`, it means you are trying to save a non-string into extras.

### SQLAlchemy literal SQL queries
All textual SQL queries must be wrapped in `sqlalchemy.text`. For example,
`model.Session.execute("SELECT ...")` becomes
`model.Session.execute(sa.text("SELECT ..."))`. Whenever possible, migrate
to the query builder, e.g. `sa.select(...).where(...)`

### SQLAlchemy new query builder.

It's preferable to build statements using `sa.select()`, instead of
`model.Session.query`. The former option produces session-agnostic queries that
are a bit more flexible in complex cases.

Both syntaxes are equally supported by SQLAlchemy and have no difference in
performance(query calls select internally). Personally, I found
`sa.select` much more convenient when logic scales, but for simple queries it
may be a bit verbose.

## Plugins 

### Default resource views in IPackageController

If `IPackageController.after_update` is used to create default resource views,
move this code to the `action_succeeded` signal subscribed to `resource_update`
sender. The logic of package_update was changed, and it will cause a SQL transaction
error if you try to update the resource before the action is finished

### Do not use model from context

Replace all `context["model"]` with `from ckan import model`

### e2e tests

Make sure `test.ini` contains `ckan.site_url` and `SESSION_COOKIE_DOMAIN`
options, and they both point to the same domain. `ckan.site_url` is required for JS and correct
redirects. `SESSION_COOKIE_DOMAIN` is required for correct session
handling. Without it, flash messages will be lost after redirect.


```ini
ckan.site_url = http://localhost:5000
SESSION_COOKIE_DOMAIN = localhost
```

## Frontend 

### Search page

Blocks `primary_content` and `secondary_content` now include snippets with
results and facets. Either switch to these snippets to enable HTMX
support(depending on site customizations, you may need to update custom
templates), or do not use these snippets to disable HTMX. 

Note, blocks
`page_primary_action`, form, `package_search_result_list` and pagination
were moved from `package/search.html` to `package/snippets/search_results.html`

### API token list

Like the search page, api tokens page was rewritten to HTMX, and now delegates the form
and token table to snippets. 


## JS

### Bootstrap bundling

Bootstrap is no longer part of the `base/main` preload. If your JS modules require bootstrap make sure to load it explicitly, instead of:

```
openlayers_js:
  extra:
    preload:
      - base/main
```

do

```
openlayers_js:
  extra:
    preload:
      - base/main
      - vendor/bootstrap

```

Otherwise you will get errors when trying to access bootstrap methods:

```
Uncaught TypeError: info.tooltip is not a function
    _onReady http://localhost:5310/js/ol_preview.js:279
    jQuery 10
    initialize http://localhost:5310/js/ol_preview.js:92
    createInstance http://localhost:5310/base/javascript/module.js:338
    initializeElement http://localhost:5310/base/javascript/module.js:307
    each jQuery
    initializeElement http://localhost:5310/base/javascript/module.js:303
    initialize http://localhost:5310/base/javascript/module.js:280
    jQuery 2
    initialize http://localhost:5310/base/javascript/module.js:279
    initialize http://localhost:5310/base/javascript/main.js:46
    jQuery 16
    getLocaleData http://localhost:5310/base/javascript/client.js:82
    initialize http://localhost:5310/base/javascript/main.js:44
    <anonymous> http://localhost:5310/base/javascript/main.js:89
    jQuery 13
 ol_preview.js:279:22

```



### POST forms

Add CSRF token to all forms that use the POST method

## Misc

### Storage

If portal does not use any storage extension, configure default storage and enable uploads:


```ini
ckan.uploads_enabled = true
ckan.files.storage.default.type = ckan:fs
ckan.files.storage.default.path = %(ckan.storage_path)s
ckan.files.storage.default.initialize = true
```

