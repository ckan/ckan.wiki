:pencil2: _If you have any feedback or suggestion about this feature let us know creating a [Discussion](https://github.com/ckan/ckan/discussions)!_

[GitHub Codespaces](https://github.com/features/codespaces) provide an online development environment for repositories hosted on GitHub. You can get a fully functioning and customizable CKAN instance in minutes without having to install anything locally, and even submit code changes as pull requests from them.


This might interest you if you:

1. Want to try out CKAN, but want full control rather than the limited functionality of sites like https://demo.ckan.org
2. Want to contribute a change but don't want to do a full docker based or source install.
3. Want to quickly test a specific configuration or setup without installing it locally
4. Are just comfortable with Cloud-Based development!

| ⚠️ Important ⚠️ |
|-----------------|
| GitHub Codespaces have a free tier, currently 120 core-hours per month (i.e. 60h on the default 2-core VM, 30h on a 4-core VM) and 15Gb of storage, but after that you will be charged for usage. Check the [documentation](https://github.com/features/codespaces) for more details. Check your current usage in the [Billing page](https://github.com/settings/billing) of your profile to avoid unexpected charges.  |

![Screenshot of GitHub Codespaces running CKAN](https://user-images.githubusercontent.com/200230/204280300-ad7c0b53-217d-4185-8000-d08adf103480.png)


# Setting up a GitHub Codespace


1. Codespaces are created on **your own copy** of the ckan repository. You need to [fork](https://github.com/ckan/ckan/fork) the `ckan/ckan` repository. If you want to test a specific CKAN release make sure to uncheck the "Copy the `master` branch only" field (Learn more about forking in the [GitHub documentation](https://docs.github.com/en/get-started/quickstart/fork-a-repo))
2. Codespaces are created from specific branches. Select the branch that you want to create your codespace in:
  - To run a specific released version, choose the relevant release branch,eg for CKAN 2.10 -> `dev-v2.10`, for CKAN 2.9 -> `dev-v2.9`, etc
  - To run the latest development branch, select the default `master` branch
3. Once in the correct branch, click the green "Code" button, and select the "Codespaces" tab. You should see another green button to create the codespace.

![Screenshot of the button to create codespaces](https://user-images.githubusercontent.com/200230/204304283-6af66dd1-82a6-4565-be28-d98e2f951c59.png)

4. A new tab will open, and you'll see a small terminal showing setup commands. Most of these involve building the underlying Docker images, the one that CKAN will run of as well as the other services required (PostgreSQL, Solr, etc). If you are going to create codespaces often from the same branch you can use [Prebuilds](https://docs.github.com/en/codespaces/prebuilding-your-codespaces) to speed up their creation but be careful as this will increase your [storage usage](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces#billing-for-storage-usage).

![Screenshot of the codespace setup page](https://user-images.githubusercontent.com/200230/204305089-d071ff55-9a2f-4bc5-9939-8959c187babb.png)


5. After a few minutes you'll be redirecting to the codespace interface. **Be patient**! We are almost done but not there yet. The editor needs to be configured and some CKAN initialization tasks need to be performed (you can check them in the [`.devcontainer/setup.sh`](https://github.com/ckan/ckan/blob/325446fb2f68c0befd805f8918f151c76aa118b3/.devcontainer/setup.sh) file, which of course you can edit later to suit your needs). If you are not seeing a browser tab with the CKAN homepage to the right or a terminal below that says _"Running CKAN on http://localhost:5000"_, wait a bit. Eventually you should see the following:

![Screenshot of a Codespace running CKAN](https://user-images.githubusercontent.com/200230/204503062-2c52f5dd-81ce-436f-94fc-add9112303ca.png)

**Note:** Firefox users might see a _"Firefox Can't Open This Page"_ message in the Simple Browser tab instead. This is due to protections against embedding. Just open the page in a new tab using the icon in top right corner and refresh the inline browser, and the page should load fine.

# What can you do in the Codespace

What you are seeing is an instance of the [Visual Studio Code for the Web](https://code.visualstudio.com/docs/editor/vscode-web) editor. You can browse and edit all files in the CKAN repository using the tree panel to your left. Changes that you make to the source files with the editor, as well as changes to the site itself (e.g. creating organizations or datasets) will be persisted until you delete the codespace.

### Explore

It's your own CKAN demo site! You can log in using the `ckan_admin` sysadmin user (password `test1234`), which will give you full control of the UI. Try creating an Organization, adding some datasets, uploading data, etc

* [User Guide](https://docs.ckan.org/en/latest/user-guide.html)
* [Sysadmin Guide](https://docs.ckan.org/en/latest/sysadmin-guide.html)


### Customize

The site has been configured using the default settings that you get in a brand new CKAN instance but you can change any configuration in the `ckan.ini` file. The development server will refresh automatically as soon as you save your changes to reflect the new configuration.

 * [Configuration options reference](https://docs.ckan.org/en/latest/maintaining/configuration.html#ckan-configuration-file)
 * [Authorization overview](https://docs.ckan.org/en/latest/maintaining/authorization.html)

Additionally, you can install as many extensions as you want. Check the extension README for any particular instructions but they all basically follow the same pattern:

1. Open a new terminal in the bottom panel
2. Clone the extension
    ```
    git clone https://github.com/ckan/ckanext-dcat.git
    ```
3. Install the extension
    ```
    cd ckanext-dcat
    python setup.py develop --user
    ```
3. Install extra requirements (if any)
    ```
    pip install -r requirements.txt
    ```
4. Add the plugin(s) to the `ckan.plugins` configuration option in the `ckan.ini` file and save the file to refresh the server.

### Develop

You can browse the files in the CKAN source code using the tree panel on the left, open one of them and edit it. Once you save your changes, the development server will be restarted automatically.

You can commit your changes to the branch where you started the codespace in using the "Source Control" icon in the left toolbar.

* [Getting started with Visual Studio Code](https://code.visualstudio.com/docs/editor/codebasics)
* [CKAN Architecture Overview](https://docs.ckan.org/en/latest/contributing/architecture.html)

#### Database

You can run queries against the PostgreSQL database using the "SQLTools" plugin, the database icon in the left toolbar.

* [SQLTools documentation](https://vscode-sqltools.mteixeira.dev/en/home/#features)

#### Tests

To run the automated tests simply add a new terminal to the console below and run the `pytest` command:

```
pytest --ckan-ini=test-core.ini ckan ckanext
```

Or to run a specific test:

```
pytest --ckan-ini=test-core.ini ckan/tests/logic/action/test_create.py::TestMemberCreate::test_group_member_creation
```

# I need more!

* If you are finding the codespace too slow you can change the machine type to add more cores to the VM, but note that this will count towards your free allowed quota.
* If you don't like the editor, you can run the same codespace using your local [Visual Studio Code](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code) or [JetBrains IDE](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-your-jetbrains-ide) instances.
* Alternatively you can use a [Docker Compose setup](https://github.com/ckan/ckan-docker) or do a tried and tested [Source Install](https://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html) in your local computer.