After merging [this PR](https://github.com/ckan/ckan/pull/8410), SQLAlchemy is upgraded to version 2. It contains some breaking changes and certain extension requires several changes to restore functionality. The good news is that there is a way to write code in a backward compatible manner. Even better, it's possible to fix all the problems in advance, using CKAN v2.10 or v2.11 and SQLAlchemy v1.4.

The best way to prepare your extension to the new SQLAlchemy is to read through [the official migration guide](https://docs.sqlalchemy.org/en/20/changelog/migration_20.html). But there are some common patterns of using SQLAlchemy inside CKAN extensions, so, unless you are doing something fancy, you should be ok just by checking the following points:

1. Set `true` or `1` as a value for `SQLALCHEMY_WARN_20` environment variable. For example, you can run `export SQLALCHEMY_WARN_20=1`. This environment variable causes a warning whenever deprecated SQLAlchemy code is executed.
 
2. Remove from `setup.cfg`, `pyproject.toml` or whatever configuration file you
   are using for pytest, lines that suppressing deprecation warnings. I.e, the
   following/similar lines **must be removed**:

   ```
   filterwarnings =
        ignore::sqlalchemy.exc.SADeprecationWarning
        ignore::sqlalchemy.exc.SAWarning
        ignore::DeprecationWarning
   ```

3. Run tests to see all the warnings triggered by the extension. The higher
   test coverage is, the more warnings will be caught in this way. Usually
   warnings are pretty descriptive. For example:

   > RemovedIn20Warning: Passing a string to Connection.execute() is deprecated
   > and will be removed in version 2.0.  Use the text() construct, or the
   > Connection.exec_driver_sql() method to invoke a driver-level SQL
   > string. (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)

   This warning suggests using `Session.execute(text('...'))` instead of
   `Session.execute('...')`.

4. Fix issues reported via tests. There is a chance that some problems were not
   discovered via tests, so check frequent issues described in the following
   steps, even if you see no warnings.

5. Recommended: replace `Session.query(MODEL).get(ID)` with `Session.get(MODEL, ID)`

6. Required: replace `Session.execute('...')` with
   `Session.execute(sqlalchemy.text('...'))`

7. Replace direct `engine.execute` expressions with context blocks. I.e, instead of `engine.execute(...)`:
   ```python
   # when writing data to DB
   with engine.begin() as transaction:
       transaction.execute(...)

   # when reading data from DB
   with engine.connect() as conn:
       conn.execute(...)
   ```

8. MetaData constructor does not accept `bind` parameter. Prefer importing
   metadata from `ckan.model.meta`.

9. Use named (`:param`) parameters instead of positional(`%`)


As mentioned before, All these changes can be done in CKAN v2.10 and v2.11. In this case the extension will not break after CKAN v2.12 with SQLAlchemy v2 release.