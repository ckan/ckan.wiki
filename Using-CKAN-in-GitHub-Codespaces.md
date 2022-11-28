WIP

[GitHub Codespaces](https://github.com/features/codespaces) provide an online development environment for repositories hosted on GitHub. You can get a fully functioning and customizable CKAN instance in minutes without having to install anything locally, and even submit code changes as pull requests from them.

This might interest you if you:

1. Want to try out CKAN, but want full control rather than the limited functionality of sites like https://demo.ckan.org
2. Want to contribute a change but don't want to do a full docker based or source install.
3. Want to quickly test a specific configuration or setup without installing it locally
4. Are just comfortable with Cloud-Based development!

| ⚠️ Important ⚠️ |
|-----------------|
| GitHub Codespaces have a free tier, currently 120 core-hours (i.e. 60h on the default 2-core VM, 30h on a 4-core VM) ad 15Gb of storage, but after that you will be charged for usage. Check the [documentation](https://github.com/features/codespaces) for more details. Check your current usage in the [Billing page](https://github.com/settings/billing) of your profile to avoid unexpected charges.  |


![203296582-5228e7ca-d731-4a55-985f-50d434b1b66a](https://user-images.githubusercontent.com/200230/204280300-ad7c0b53-217d-4185-8000-d08adf103480.png)

# Setting up a GitHub Codespace

Codespaces are created on your own copy of the ckan repository. You need to fork the `ckan/ckan`


Changes that you make to the source files with the editor (you get a Visual Studio Code for the Web editor) as well as changes to the site itself (database, solr) will be persisted until you delete the codespace.

![Screenshot from 2022-11-22 11-55-56](https://user-images.githubusercontent.com/200230/203296809-dabcf129-349c-4827-8097-b0fc2b2bc8a3.png)


They ain't free but they have a generous free tier (60 hours per month using the default slowest VM) so I think it could be a very interesting option for users who:
1. Want to try out CKAN, allowing them to have full control and customize their own demo site, something that sites demo.ckan.org will never allow
2. Want to contribute but don't want to do a full docker or source install. 

