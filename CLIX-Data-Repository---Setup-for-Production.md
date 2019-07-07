## Introduction
This page describes steps invovlved in setting up CLIX Data Repository using CKAN software.

## Basic Installation
1. Fork Github repo of CKAN into your personal github account
2. Change to branch with tag - 2.8.2
3. Create a new branch to make changes spcific to CLIX installation and maintanence
4. Follow steps 1 to 4 from [Installation Instructions](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-docker-compose.html)
5. For local deployment, change 'CKAN_SITE_URL' in .env file to anything of your choice like http://ckan-dev:5000
6. Run 'docker-compose up -d --build' from inside /contrib/docker folder 
# Install and modify plugins




