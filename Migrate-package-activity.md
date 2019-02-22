migrate_package_activity.py does a database migration that is separate from the ones done by 'paster db upgrade'. migrate_package_activity.py should be run *before* upgrading to CKAN 2.9 or higher, and it is designed to be safely done while CKAN is running. (You could also run the migration after upgrading to CKAN 2.9, but it must be run before upgrading any higher.)

## What it does
migrate_package_activity.py works out what the dataset looked like after every change, and stores them in the Activity Stream. These detailed views can be viewed in CKAN 2.9 or higher by admins and optionally the public too. They are shown in the Activity Stream pages:

<img width="345" alt="screen shot 2018-05-12 at 10 32 47" src="https://user-images.githubusercontent.com/307612/39955991-f263db5a-55cf-11e8-8f1f-1ebeb733fd41.png">

## Why do it while CKAN is running?
This migration can take a long time. CKAN can be running during the migration without any problem, and modern practice is to absolutely minimize downtime.

## How to upgrade and migrate

### If you're upgrading from CKAN 2.8 or earlier

Migrate before you upgrade:

    cd /usr/lib/ckan/default/src/ckan/
    wget https://raw.githubusercontent.com/ckan/ckan/3484_revision_ui_removal2/ckan/migration/migrate_package_activity.py
    wget https://raw.githubusercontent.com/ckan/ckan/3484_revision_ui_removal2/ckan/migration/revision_legacy_code.py
    python migrate_package_activity.py -c /etc/ckan/production.ini

Now you can upgrade CKAN as normal to 2.9 and beyond.

### If you tried to upgrade from CKAN 2.8 (or earlier) to CKAN 2.9 and it stopped at 'paster db upgrade'

Once you've upgraded the CKAN code to 2.9 or later, it won't let you do the 'paster db upgrade' step until you've done the migrate_package_activity.py.

Optionally you can get CKAN running again:

1. Downgrade your CKAN code back to be in step with the CKAN database version
2. Start the CKAN server again

Whether or not got CKAN running again, you need to do the package activity migration
as follows:

1. Download the package activity migration code:

       cd /usr/lib/ckan/default/src/ckan/
       wget https://raw.githubusercontent.com/ckan/ckan/3484_revision_ui_removal2/ckan/migration/migrate_package_activity.py
       wget https://raw.githubusercontent.com/ckan/ckan/3484_revision_ui_removal2/ckan/migration/revision_legacy_code.py

2. Run the package activity migration:

       python migrate_package_activity.py -c /etc/ckan/production.ini

## Questions

For help, ask on stackoverflow and tag it: #ckan