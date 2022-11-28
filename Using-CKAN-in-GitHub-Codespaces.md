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


1. Codespaces are created on **your own copy** of the ckan repository. You need to [fork](https://github.com/ckan/ckan/fork) the `ckan/ckan` repository. If you want to test a specific CKAN release make sure to uncheck the "Copy the `master` branch only" field (Learn more about forking in the [GitHub documentation](https://docs.github.com/en/get-started/quickstart/fork-a-repo))
2. Codespaces are created from specific branches. Select the branch that you want to create your codespace in:
  - To run a specific released version, choose the relevant release branch,eg for CKAN 2.10 -> `dev-v2.10`, for CKAN 2.9 -> `dev-v2.9`, etc
  - To run the latest development branch, select the default `master` branch
3. Once in the correct branch, click the green "Code" button, and select the "Codespaces" tab. You should see another green button to create the codespace.

![Screenshot from 2022-11-28 15-35-26](https://user-images.githubusercontent.com/200230/204304283-6af66dd1-82a6-4565-be28-d98e2f951c59.png)

4. A new tab will open, and you'll see a small terminal showing setup commands


https://user-images.githubusercontent.com/200230/204304480-e2ef1268-9154-428b-9cf0-b5544ec12351.mp4



5. dsadas

Changes that you make to the source files with the editor (you get a Visual Studio Code for the Web editor) as well as changes to the site itself (database, solr) will be persisted until you delete the codespace.

![Screenshot from 2022-11-22 11-55-56](https://user-images.githubusercontent.com/200230/203296809-dabcf129-349c-4827-8097-b0fc2b2bc8a3.png)


They ain't free but they have a generous free tier (60 hours per month using the default slowest VM) so I think it could be a very interesting option for users who:
1. Want to try out CKAN, allowing them to have full control and customize their own demo site, something that sites demo.ckan.org will never allow
2. Want to contribute but don't want to do a full docker or source install. 

