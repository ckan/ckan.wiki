This describes migrating CKAN extensions to Python 3, to be paired with the forthcoming release of CKAN 2.9, as Python 2 went EOL on 31st December 2019.

*Note*: this page is a work in progress, it will get updated as [CKAN 2.9 is completed](https://github.com/ckan/ckan/projects/3) and we pool info on getting extensions running. Please contribute.

## Contents
* [Modernization](#modernization)
* [Python 3 preparation](#step-by-step-workflow)

## Modernization

Even before you think about Python 3, there are often plenty of things to modernize in your extension, which can be done on Python 2 and CKAN 2.8:

* If your extension has any controllers (`IMapper` + `BaseController`), they need converting to blueprints (`IBlueprint`). (They will still work in CKAN 2.9, but not 3.0)
* Travis CI updated (compare with, for example [ckanext-xloader](https://github.com/ckan/ckanext-xloader) ). CI should:
    * run tests on CKAN 2.6, 2.7, 2.8 (last three releases) and master
    * run Flake 8 tests that will flag any basic Python 3 compatibility issues
* Check if any extension dependency is Python 2 only. Replace if so.
* All imports through the ckan.plugins.toolkit. Use [ckantoolkit](https://github.com/ckan/ckantoolkit) if necessary.
* Add to the README a [compatibility table](https://github.com/davidread/ckanext-downloadall#requirements), to be ultra clear about the status of the work to add CKAN 2.9 compatibility.

Once you've done these modernizations, it's a good moment to test, merge and release them, before moving onto Python 3 work. This benefits us in the lean tradition of small batch sizes bringing forward downstream work and users finding any issues as early as possible.

## Python 3 preparation

These are things we know need to change to run on Python 3 (with the forthcoming CKAN 2.9 release). But we don't think they are sufficient - to test the actual functionality of course we need to wait until core CKAN runs Python 3.

Aim to keep Python 2 compatibility as well, for existing CKAN 2.8 users have a smoother upgrade path.

1. Create a separate WIP branch (e.g. call it `py3`)
   
   While CKAN itself uses the `master` branch as dev and new releases turn into branches at some point, it seems that the community expects `master` branch of extensions to be stable. Nobody wants to get CKAN broken by doing `git pull origin master` from the extension folder, so don't put unstable code into the `master` branch.

2. Move `ckanext/ext/plugin.py` into the `ckanext/ext/plugin/__init__.py`. 
   
   This won't break anything, as the import path for the plugin won't be changed. Why you need this? Because you'll likely have some logic that should be conditionally applied based on CKAN/Python version. While you can just use `six.PY3` and `ckan.plugins.toolkit.requires_ckan_version`, you'll probably get lost in the woods of conditional imports, method calls, etc. Instead, I suggest to make main plugin(`__init__.py`) that contains all the shared logic and has only one conditional import - depending on the CKAN version, you'll import either `ckanext/ext/plugin/flask_plugin.py` or `ckanext/ext/plugin/pylons_plugin.py`, each of those sub-plugins contains only version-specific logic and imports. 
  But you need to update relative paths, as now file-tree has changed. enable `absolute_imports` for python modules, and check, whether you registering any new directories(templates, resources, translations). For example, you'll likely make following change: 
   ```python
   p.toolkit.add_template_directory(config, "templates")
   # -> 
   p.toolkit.add_template_directory(config, "../templates")
   ```
3. Remove the version-dependent code from the original plugin(`IMapper`/`IBlueprint`)
4. Create `ckanext/ext/plugin/flask_plugin.py` and `ckanext/ext/plugin/pylons_plugin.py`. Each of those files contains version-specific plugin-mixin (just ordinary CKAN plugin). In our case, `flask_plugin` adds new routes via blueprint, and `pylons_plugin` is doing it via before_map from IMapper.
5. Depending on current CKAN version, import one of the sub-plugins into main plugin 
   ```python
   try:
       tk.requires_ckan_version("2.9")
   except CkanVersionException:
       from ckanext.ext.plugin.pylons_plugin import MixinPlugin
   else:
       from ckanext.ext.plugin.flask_plugin import MixinPlugin
   ```
6. Add version-specific plugin as a mixin to the main plugin class
   ```python
   class MyPlugin(MixinPlugin, p.SingletonPlugin):
     ...
   ```
7. If plugin registers CLI commands, add `ckanext/ext/cli.py` with relevant logic. 

   CKAN is using [Click](https://click.palletsprojects.com/en/7.x/) for CLI commands. One can integrate new command into existing ecosystem via `IClick` interface (new in CKAN 2.9):

   ```python
   class ExtPlugin(p.SingletonPlugin)
            p.implements(p.IClick)
            # IClick
            def get_commands(self):
                """Call me via: `ckan hello`"""
                import click
                @click.command()
                def hello():
                    click.echo('Hello, World!')
                return [hello]
   ```
8. Create `webassets.yml` for resources ([Documentation](https://github.com/ckan/ckan/wiki/Python-3-migration-guide-for-extensions)
  
   Basically, there are two main cases here. If you were not using `resource.config`, you probably have some files, like `ckanext/ext/fanstatic/script.js` and `ckanext/ext/fanstatic/style.css`. If you are registering fanstatic directories, those files are included inside `base.html`(or any other template) as following:
   ```
   {% block scripts %}
     {{ super() }}
     {% resource 'ckanext-ext/script.js' %}
   {% endblock scripts %}
   {% block styles %}
     {{ super() }}
     {% resource 'ckanext-ext/style.css' %}
   {% endblock styles %}
   ```
  
   Instead, you need to create `ckanext/ext/fanstatic/webassets.yml` with the following content:
   ```yaml
   ext_script:  # name of the asset
     filters: rjsmin # preprocessor for files. Optional
     output: ckanext-ext/extension.js  # actual path, where the generated file will be stored
     contents: # list of files that are included in the asset
       - script.js
   ext_style:  # name of asset
     output: ckanext-ext/extension.css  # actual path, where generated file will be stored
     contents: # list of files that are included into asset
       - style.css
   ```
   And include those assets into the template:
   ```
   {% block scripts %}
     {{ super() }}
     {% asset 'ckanext-ext/ext_script' %}
   {% endblock scripts %}
   {% block styles %}
     {{ super() }}
     {% asset 'ckanext-ext/ext_style' %}
   {% endblock styles %}
   ```

   Make sure, that you've created separate groups for js and CSS files - currently, it's not possible to create an asset(bundle) that contains both types. It becomes more relevant if you've used `resource.config`. In this case, it's probably can look like:
   ```
   [groups]
   ext = script.js
         style.css
   ```
   And inside the template:
   ```
   {% block scripts %}
     {{ super() }}
     {% resource 'ckanext-ext/ext' %}
   {% endblock scripts %}
   ```

   In the case of `fanstatic`, it was possible to mix CSS and js into a single asset(named `ext`). For `webassets` you have to split those files into two independent groups(`ext_script` and `ext_style`). So, after migration from `resource.config` to the `webassets.yml`, you'll still have to update template:
   ```
   {% block scripts %}
     {{ super() }}
     {% asset 'ckanext-ext/ext_script' %}
   {% endblock scripts %}
   {% block styles %}
     {{ super() }}
     {% asset 'ckanext-ext/ext_style' %}
   {% endblock styles %}
   ```
9. Optionally. Create pylons/flask subfolders for templates. Or, at least, make sure you are not using any global variables(especially `c`) in templates and use correct url_for arguments(controller-action for <2.8, and dot-named routes for newer CKAN versions). 

   * You are likely will receive an error in CKAN <2.9, if you are using an `asset` tag, as it wasn't registered yet. This can be solved via creating separate snippets for fanstatic's resource (`ckanext/ext/templates/ext/snippets/ext_resource.html` and `ckanext/ext/templates/ext/snippets/ext_asset.html`) and then including one of those files depending on CKAN version:
     ```
     {% block scripts %}
        {% set type = 'asset' if h.ckan_version() > '2.9' else 'resource' %}
        {% include 'ext/snippets/ext_' ~ type ~ '.html' %}
     {% endblock scripts %}
     ```
   * `package` controller was divided into `dataset` and `resource` blueprints. Update `link_for` and `url_for`:
     ```
     {# BEFORE #}
     {% link_for _('Datasets'), controller='package', action='search' %}
     {# AFTER #}
     {% link_for _('Datasets'), controller='dataset' if h.ckan_version() > '2.9' else 'package', action='search' %}
     ```
   
10. Replace `paste.deploy.converters` and `paste.config` with `ckan.plugins.toolkit`

    Actually, you can leave `paste` inside `pylons_plugin.py` if it will be imported only for CKAN <= 2.8

11. Change `nose` to pytest - (related [PR](https://github.com/ckan/ckan/pull/4996)).

    To continue testing under CKAN 2.8 and earlier (for at least a few months), and since that needs nose instead of pytest, copy the existing tests into a 'nose' sub-directory:

        mkdir ckanext/xloader/tests/nose
        cp ./ckanext/xloader/tests/* ./ckanext/xloader/tests/nose/
        git add ckanext/xloader/tests/nose/*

    Add file conftest.py so that pytest's ``--ckan-ini`` option works in your extension e.g. https://github.com/ckan/ckanext-dcat/blob/c1af554f048a28077aa1364a2edf4401793bea97/conftest.py

    You may wish to follow the Travis set-up done here: https://github.com/ckan/ckanext-dcat/pull/173/files

    Remove imports of `nose.tools`. Add: `import pytest`

    Asserts:
    ```
    assert_equal(x, y) -> assert x == y
    eq_(x, y)          -> assert x == y
    assert_in(x, y)    -> assert x in y

    assert_raises(exc, func, *args)     -> with pytest.raises(exc):
                                               func(*args)

    with assert_raises(exc) as cm:      -> with pytest.raises(RuntimeError) as excinfo:
       func(*args)                             func(*args)
    assert 'error msg' in cm.exception     assert 'error msg' in str(excinfo.value)
    ```

    Common things can be done with these decorators, added to test classes or methods:
    ```
    @pytest.mark.usefixtures(u"clean_db")  # instead of calling helpers.reset_db() or model.repo.rebuild_db()
    @pytest.mark.usefixtures(u"clean_index")  # instead of search.clear_all()
    @pytest.mark.usefixtures(u"reset_env")  # if you set any environment variables
    ```

    If you need a plugin, you need these two decorators:
    ```
    @pytest.mark.ckan_config("ckan.plugins", "test_feed_plugin")  # instead of plugins.load() /unload
    @pytest.mark.usefixtures("with_plugins")
    ```

    Creating fixtures:
    ```
    @classmethod
    def setup_class(self):
        ... 

    ->

    @pytest.fixture(autouse=True)
        setup_test_search_index()
    def initial_data(self, clean_db, clean_index):
        ...
    ```

    Mocking actions:
    ```
    @helpers.mock_action("datapusher_submit")
    def test_submit(mock_datapusher_submit):
        assert not mock_datapusher_submit.called
    
    ->

    from ckan.logic import _actions

    def test_submit(monkeypatch):
        func = mock.Mock()
        monkeypatch.setitem(_actions, 'datapusher_submit', func)
        func.assert_not_called()
    ```


12. Futurize code! (`pip install future; futurize ckanext -w`)

    Not sure about this step, but extensions should work well with different versions of CKAN and python, so using `if` + `six` may be too cumbersome and there will be more chances to miss something. In addition, it(theoretically) will be much easier to make clean-up for the future, when the extension's maintainer decides to drop Python2 support.

13. Run tests for Python 2 and 3 on Travis

The goal is to end up with a setup like this:

![Travis](https://i.postimg.cc/tC0WJpPr/Screenshot-2020-02-27-ckan-ckanext-harvest-Travis-CI.png)

That is:

* Flake 8 stage to flag incompatibilities with Python 3
* Nose tests run on CKAN <= 2.8
* pytest tests run on CKAN >= 2.8, both on Python 2 and Python 3

Here's an example `.travis.yml` that you can modify to your needs:

```yaml
language: python
dist: trusty
group: deprecated-2017Q4
services:
    - redis
    - postgresql

install: bash bin/travis-build.bash

script: bash bin/travis-run.bash

stages:
  - Flake8
  - Tests

jobs:
  include:
    - stage: Flake8
      python: 2.7 
      env: FLAKE8=True
      install:
        - pip install flake8==3.5.0
        - pip install pycodestyle==2.3.0
      script:
        - flake8 --version
        # stop the build if there are Python syntax errors or undefined names
        - flake8 . --count --select=E901,E999,F821,F822,F823 --show-source --statistics --exclude ckan
        # exit-zero treats all errors as warnings.  The GitHub editor is 127 chars wide
        - flake8 . --count --max-line-length=127 --statistics --exclude ckan --exit-zero
    - stage: Tests
      python: "2.7"
      env: CKANVERSION=master
    - python: "3.6"
      env: CKANVERSION=master
    - python: "2.7"
      env: CKANVERSION=2.8
    - python: "2.7"
      env: CKANVERSION=2.7
    - python: "2.7"
      env: CKANVERSION=2.6

cache:
  directories:
    - $HOME/.cache/pip

```

You should then adapt the scripts for building ([travis-build.bash](https://github.com/ckan/ckanext-harvest/blob/master/bin/travis-build.bash)) and running ([travis-run.bash](https://github.com/ckan/ckanext-harvest/blob/master/bin/travis-run.bash)) to your extension needs.

The more important thing to consider is use the `$CKAN_MINOR_VERSION` and `$PYTHON_MAJOR_VERSION` to conditionally execute Python 2 / CKAN <= 2.8 or Python 3 / CKAN >= 2.9 commands. For instance:

```bash
if (( $CKAN_MINOR_VERSION >= 9 )) && (( $PYTHON_MAJOR_VERSION == 2 ))
then
    pip install -r requirements-py2.txt
else
    pip install -r requirements.txt
fi
```
or

```bash
if (( $CKAN_MINOR_VERSION >= 9 ))
then
    ckan -c test.ini harvester initdb
else
    paster harvester initdb -c test.ini
fi
```

