Installation Guide
==================


- [Installation Guide](#installation-guide)
- [Frontend](#frontend)
- [Elasticsearch Docker Container](#elasticsearch-docker-container)
- [Installation and configuration of Elasticsearch](#installation-and-configuration-of-elasticsearch)
- [ETL process installation](#etl-process-installation)
  - [Execution requirements](#execution-requirements)
  - [Python requirements](#python-requirements)
  - [Configure data extraction](#configure-data-extraction)
  - [Pywikibot configuration](#pywikibot-configuration)
  - [Set environment variables for importing python modules](#set-environment-variables-for-importing-python-modules)


# Frontend
To start the frontend:

- download and install Node.js.
- open a terminal and install Angular CLI globally: `npm install -g @angular/cli`
- navigate to project files and type **npm install** to install all packages of the project
- for development mode: `npm run start:de` from `ddk-artbrowser/app` folder, app will be available in a browser on `localhost:4200/de`

- for deployment: `npm run build-locale` on server and copy files to target directory

Frontend configuration:

- default Elasticsearch url is 'https://cai-ddk-art-browser.fbi.h-da.de/api/_search'

- To change Elasticsearch url to another server, change the elasticEnvironment variable in  in `app/src/environments/environment.ts

# Elasticsearch Docker Container
The repository provides a Dockerfile for building and running a local elasticsearch instance inside a docker container:

- install docker 
- build and run the image via the provided helper script: `etl/docker_elastic.sh` or `etl/docker_elastic.bat`
- the script will kill old instances of the docker container

# Installation and configuration of Elasticsearch

To install the Elasticsearch server pick the correct installation method for your operating system here: [Installing Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/install-elasticsearch.html).

On the server Elasticsearch was installed with the advanced packaging tool (apt). It runs currently under version 7.0.0 because there were problems updating Elasticsearch. Because of this apt-get update won't update the Elasticsearch server package at the moment (Elasticsearch was removed from apt-get update list). The Ubuntu installation for the server is described on this link: [Install Elasticsearch with Debian Package](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/deb.html)

The Elasticsearch directory layout can be viewed here: [Elasticsearch directory layout](https://www.elastic.co/guide/en/elasticsearch/reference/2.3/setup-dir-layout.html#_deb_and_rpm)

To configure the server you need to make changes in the `elasticsearch.yml` file which is located in `/etc/elasticsearch` (or somewhere else depending on your OS). The `elasticsearch.yml` file can be found in the repository [/etl/upload_to_elasticsearch](https://github.com/hochschule-darmstadt-UAS/ddk-artbrowser/blob/master/etl/elasticsearch.yml). To enable the snapshot feature, which is used for index swapping, you need to provide a backup directory. On the server we use `/var/lib/elasticsearch/backup` this also depends on the operating system but it is necessary to set this backup directory in order to run the `elasticsearch_uploader.py` script.

After all changes were written to `elasticsearch.yml` you need to restart the Elasticsearch server which can be done by following commands:

Stop the Elasticsearch server
```
sudo systemctl stop elasticsearch.service
```

Start the Elasticsearch server
```
sudo systemctl start elasticsearch.service
```

Further information about this can be found here: [Starting Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/starting-elasticsearch.html)

The Nginx server forwards every search query to the Elasticsearch server (Nginx is the reverse proxy for Elasticsearch). The reason for this is that the Elasticsearch server must not be accessed from the outside via its REST interface. If this would be possible anyone could delete indices, documents, snapshots and so on.

[[files/software-architecture/ElasticSearchNginxAngularFrontend.png]]

The configuration for this can be found in `/etc/nginx/sites-enabled/default`

With the new multilanguage feature the endpoints have changed and are not the same as in the picture above but the concept stays the same.

# ETL process installation

## Execution requirements

The scripts which extract data from wikidata for the DDK-ArtBrowser are using the programming language Python.
To execute them following programs are required:
- Python3 version >3.7 available at https://www.python.org/downloads/
  - > sudo apt-get install python3
- Python3 package manager pip3
  - > sudo apt-get install pip3


Installation on ubuntu (with apt):
- First add Personal Package Archives (PPA) for nodejs with curl
  - > sudo apt-get install curl
  - > curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
- Install nodejs with apt-get
  - > sudo apt-get install nodejs

The versions are recommendations older versions may work.

When python is installed the dependencies for the DDK-ArtBrowser code can be installed.

In order to install the dependencies run the install_etl.sh script.
> ./install_etl.sh

or on Windows
>./install_etl.bat

## Python requirements

To install all required python packages execute the following command in the script directory.
If you run `etl-setup.sh`(https://github.com/hochschule-darmstadt-UAS/ddk-artbrowser/blob/master/etl/etl-setup.sh) this will be performed within the script.

> Creation and activation of a python virtual environment
> pip3 install -r requirements.txt

- [/etl/etl.sh](https://github.com/hochschule-darmstadt-UAS/ddk-artbrowser/blob/master/etl/etl.sh)
