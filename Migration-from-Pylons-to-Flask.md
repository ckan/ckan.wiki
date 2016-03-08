*Note*: this page is a work in progress, it will get updated as the migration progresses


***

## Rationale

CKAN development started around seven years ago. At that time Pylons was one of the most advanced web frameworks out there so it was chosen as the basis for CKAN and its ecosystem of extensions. As time has gone by though, Pylons has lost user base. In fact Pylons has been deprecated in favour of a new framework called Pyramid. For a number of historical reasons, the version of Pylons that CKAN uses (0.9.7) is not the last supported one (1.0).

All this means that CKAN is stuck with a framework that does not have traction among the Python community and with old versions of libraries which may contain bugs or vulnerabilities. We are now at a point where this is actually preventing CKAN evolution and adds a significant amount of technical debt.

The alternative of choice from the CKAN tech team is [Flask](http://flask.pocoo.org/), a modern, light-weighted web framework with a wide user base and a rich ecosystem of plugins. Migrating to Flask will not also bring the CKAN code base more up to speed with modern Python libraries but also make contributions from external developers much more likely. 

## FAQ

### Why Flask?

As big as CKAN's code base is, the actual features needed from an external web framework are not many. A significant amount of code is custom and specific to CKAN needs. This fits well with Flask's light-weight / microframework approach and we can only use the low-level features we need for handling web requests like middleware, routing, etc. It is also more likely that the migration will be able to be done in smaller steps without breaking existing functionality.

The main reason though is that Flask is widely known and used across the Python community, has a low barrier to entry and has a rich ecosystem of extensions, which will hopefully encourage more contributions.

### Why not Pyramid?

Even though migrating to Pyramid from Pylons seems like a natural move, as mentioned before we are actually not using a great deal of Pylons features and we felt that Pyramid didn't have the same level of usage and contributions.

### Why not Django?

Django is massively popular but the task of migrating the existing code base and extension to Django concepts and tools would have been a much larger undertaking.


## Approach

Pylons is too embedded in the CKAN source code to attempt a complete rewrite in one go. Maintaining compatibility with existing sites and extensions also needs to be taken into account. Instead, the suggested approach is to start a step by step transition to a Flask only application using both libraries side by side and focusing on the more important or manageable tasks first. Crucially, a first stage of auditing all uses of Pylons in the CKAN code base would be performed to identify potential issues and critical points.


* Audit of Pylons use in the CKAN code base, including (See https://github.com/ckan/ckan/wiki/Pylons-imports):
    - code occurrences
    - potential replacements or refactorings needed
    - plugins toolkit objects that need to be migrated
    - plugin interfaces that may be affected by the change
* Create Flask middleware with Flask-specific logic that can run side by side with the Pylons one (See [#2845](https://github.com/ckan/ckan/issues/2845) and https://github.com/ckan/ckan/tree/2845-wsgi-dispatcher)
* Provide [shims](https://github.com/plasticboy/vim-markdown.git) for commonly used Pylons objects like `config`, `c`, etc. (See [#2842](https://github.com/ckan/ckan/issues/2842) and [#2843](https://github.com/ckan/ckan/issues/2843))
* Add deprecation messages that warn against the direct import of Pylons objects from extensions.
* Move selected controllers to use the Flask stack, including routing and template rendering
* Remove direct imports from Pylons the CKAN code
* ...
