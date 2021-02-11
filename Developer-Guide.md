Developer Guide
=================


- [Developer Guide](#developer-guide)
- [Development Workflow](#development-workflow)
  - [Branch Naming Conventions](#branch-naming-conventions)
- [Add new entity](#add-new-entity)
  - [Add new path for the xml file](#add-new-path-for-the-xml-file)
- [Tools](#tools)
  - [Loadtests](#loadtests)
  - [Locust](#locust)
    - [Installation](#installation)
    - [Configuration](#configuration)
    - [Start Test](#start-test)
  - [Artillery.io](#artilleryio)
    - [Installation](#installation-1)
    - [Configuration](#configuration-1)
    - [Start Test](#start-test-1)
  - [Results](#results)
- [Language support](#multi-language-support)
  - [Client/Labels](#clientlabels)
    - [Add new label](#add-new-label)
- [Configure a cron job](#configure-a-cron-job)
- [Naming conventions for the backend](#naming-conventions-for-the-backend)
  - [Pre-commit installation for uniform code formatting and code quality checks](#pre-commit-installation-for-uniform-code-formatting-and-code-quality-checks)


# Development Workflow

To structure the workflow we use Github and the tools it provides.

1. Always start with an Issue. If you have a feature you want to have implemented or you found a bug in the software write an Issue. There is a template for feature requests configured which provides a guideline how the issue should be structured. The following questions should be answered:
    - Why do you want this feature?
    - What goals should be achieved?
    - What solution are you proposing?
    - What possible other solution have you thought about?
    - What effects does your solution have on other code / future development
    - What are acceptance criteria? When is the feature complete?

2. The issue is being assigned to the appropriate team. The team finds and organizes its work packages itself. All changes are beeing made in a feature branch to minimize the implications and side effects with other teams.

3. When the feature has been developed the team creates a pull request, to merge the new code into the staging branch, and requests a code review from the maintainers. The maintainer then reviews the Code and discusses any ambiguities that may arise.

4. On a push event to the protected staging branch (= the merge of a pull request), Github-Actions will deploy the frontend build and the new ETL code to the staging system via SFTP using the `ddkops` user. The staging system can then be manually inspected [here](https://cai-ddk-art-browser-staging.fbi.h-da.de/).

5. The same applies to the live system on push events to the protected master branch. Except that the [related Github Action](https://github.com/hochschule-darmstadt-UAS/ddk-artbrowser/actions?query=workflow%3ADEPLOY_PRODUCTION) needs to be started manually (by clicking on `run workflow` and choosing the branch `master`).

## Branch Naming Conventions
A branch should be named \<issueNumber>/<issueName(snake_case)> example: 166/Automated_crawling_for_live_server

# Add new entity
A new entity is created in its own class in the "enitites" directory. Within this file, the data is read from the lido-xml-file and parsed into an object. The parse()-methods are called in the "artwork" class. The path for the xml-file will be to hand over the constructor for the respective Lido object. The method for parsing the ID is in the constructor also called. This is necessary for the check for redundancies after the constructor call done in artwork. If this ID does not exist in the list, the remaining data are read out of the xml file, parsed into the object and inserted into the list provided for it.
In addition, the new class must have a clear()-method and a **\_\_json_repr\_\_()**-method. The clear()-method is used to clear the previously loaded XML tree from memory. This is necessary because otherwise the memory will be overloaded and the XML file cannot be imported. The clear()-method must therefore be called after parsing the Lido object in the artwork class in order to improve the memory performance. The **\_\_json_repr\_\_()**-method parses the object into a JSON object and returns it.

After the class, its methods and the calls have been programmed, the calc_count()-method in the class "artwork" can be adjusted. This is important for the ranking of the objects. More information on this topic can be found in the **System Architecture** section.

In the "main.py" then only the individual calls for the ranking of the objects and the method
write_to_json() must be called. This method will writes the objects in a json file.

## Add new path for the xml file
Paths for the xml file are entered in "xpaths.py". Here the name of the main path starting with the keyword "Artwork". Followed by the name of the entity. For the individual values, the name of the path begins with the name of the Entity and followed by the name of the value.

# Run the ETL Process
The following steps should be executed from within the `etl/` directory.
* First run `etl-setup.sh` to setup the python virtual environment and install the required dependencies
* Now put your LIDO XML files into the created `input/` directory
* Run `etl.sh` to parse the XML files and upload the resulting JSON files (placed in the `output/` directory into elasticsearch

# Tools
- Backend: 
    - Elasticsearch
    - Nginx

- Backend (Batch):
    - Python
    - NodeJS

- Frontend:
    - Angular
    - Typescript

- CI / CD
    - Github-Actions

## Loadtests
The following guide shows all the steps necessary to perform the minimal load testing needed for this project. All configuration files can be edited to add new tests or change the existing ones for new functions.

The results can be found at the bottom in the [Results](#results) section.

## Locust
### Installation
```
$ python3 -m pip install locustio
```

### Configuration
The get requests which are fired can be defined in the TaskSet. This can be easily extended. More examples can be found in the [Locust documentation](https://docs.locust.io/en/stable/). 
Each request is executed with the same weight, this could be changed to give emphasis to special requests. The time in which the generated users are executing the given tasks can also be changed via the parameters.

### Start Test
To run Locust with the given configuration file simply execute the following code in your console:
```
$ locust -f path/to/file/test.py
```
In this project it would be located at:
```
$ locust -f app/loadtests/locust/test.py
```

After executing the web interface can be used to start the tests. It is locally reachable under
```
http://127.0.0.1:8089
```
on this page you can enter the host on which to execute the tests on, in this case it would be
```
https://cai-ddk-art-browser.fbi.h-da.de/
```
or the staging url if you would like to test there.
Then you enter the number of users to simulate and the rate how the users should be spawned.

To run Locust without the web interface simple change the run command to:
```
$ locust -f app/loadtests/locust/test.py --no-web -c 1000 -r 100
```
The no-web flag tells locust not to use the web interface, the `-c` specifies the number of Locust users to spawn, and the `-r` specifies the hatch rate, the number of users to spawn per second.

When using the web version, all generated test date can be found under the download tab.

When using the `--no-web` flag, you must add `--csv=exampleName` to your command.



## Artillery.io

### Installation
Once Node.js is installed, install Artillery with:
```
npm install -g artillery
```
Check for successful installation with:
```
artillery -V
```
### Configuration
The config file can be found under 
```
loadtests/artillery/test.yml
```
It has the exact same functionality as the locust test file. 
A flow of actions is defined which is executed by each user. 
The duration and arrival rate define the time the phase is executed and how many virtual users arrive every second.
More information and examples can be found in the [Artillery Documentation](https://artillery.io/docs/).

### Start Test
To run the test simply enter:
```
artillery run loadtests/artillery/test.yml
```
A intermediate report will be printed every 10 seconds to the terminal, followed by an aggregate report at the end of the test.

## Results

The test results can be found on the NextCloud under `documents/Implementation/Loadtest results`. 

The file named `requests` shows all the send requests to the server with detailed information showing:

* Number of requests
* Number of failures
* Median response time
* Average response time
* Minimal response time 
* Maximal response time
* Average Content Size
* Requests per second

The `distribution` file shows the percentage of request completed in the given time interval.

In the table below it means that 50% of the total requests to the given search is completed in 310ms, 66% in 450ms and so on. All the information can be found inside of the file.

**Name**|**# requests**|**50%**|**66%**|**75%**|**80%**|**90%**|**95%**|**98%**|**99%**|**100%**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
"GET /api/\_search?q=id:Q1187408"|126702|310|450|590|690|850|940|1000|1100|554000

# ddkops infrastructure user
For infrastructure tasks, like deploying the frontend and etl code via Github-Actions and running the etl process the dedicated user `ddkops` is used. You can find all information related to how to login with this user in the project's Nextcloud server (link can be found in moodle).

# Language support
Currently the ddk-website is only available in german. At the moment we are still using i18n inside this project. If you are adding new static german text: don't do it within the HTML-files, instead do it inside **messages.de.xlf** .

## Client/Labels
To create the internationalization the i18n feature from angular is being used.  
The translation files can be found under the folder `app/src/locale`.  
The complete documentation, how you integrate and use it, can be found at the official documentation side: https://angular.io/guide/i18n

### Add new label 
If you want to translate a new label, the container element for this label must have the `i18n` property like one of these examples:
- `<h1 i18n="User welcome|An introduction header for this sample@@introductionHeader">  Hello i18n! </h1>`
- `<ng-container i18n="Title|Description@@id"> Some translated label</ng-container>`  

The complete documentation how to declare the i18n property can be read in the i18n docs.
 
After you added a new label you must create a new xlf file. This can be done with the command `npm run locale`.
Now you have a new message.xlf file in the folder `app/src/locale`. After this, the new translation value must be added to the other existing `message.{{language}}.xlf` files. Search for the given i18n id (e.g. 'artist') in the generated xlf file and copy the whole `trans-unit` to all other xlf files. At least the target value must be set after the source value in each langauge xlf files.  
Example:
```
<trans-unit id="artist" datatype="html">
   <source>Artist</source>
   <target state="final">Künstler</target>
   ...
</trans-unit>
```

# Naming conventions for the backend
* In the backend we use [pep-8](https://www.python.org/dev/peps/pep-0008/) for the python scripts as a coding convention
* For docstrings we use the google format (see https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html, http://google.github.io/styleguide/pyguide.html). For vscode there is a extension which generates these docstrings by default in the google format (see https://github.com/NilsJPWerner/autoDocstring)
* We try to use the typing library from python3 as good as possible so that we dont have to put the parameter or return types into the docstrings (see https://docs.python.org/3/library/typing.html)
* Additionally all script, file and folder names should be in snake_case 
  * except for fixed terms like field names from the data model (e.g. _parse_sourceId(...))


## Pre-commit installation for uniform code formatting and code quality checks

We use the pre-commit library (https://pre-commit.com/) to build pre-commit hooks in conjunction with prettier for frontend code formatting (javascript, typescript etc.) and black for backend code formatting (python). 

First off, please make sure that you have all packages listed by (...)\scripts\requirements.txt and (...)\app\package.json installed. 
You dont need to walk additional steps for your prettier and black configuration. However, you need to create your pre-commit hook with the pre-commit library by executing the following command:

> pre-commit install

This fetches the contents of the .pre-commit-config.yaml file in the projects root directory as parameters and builds a pre-commit file in the projects git directory based on the parsed contents.  
Afterwards your commits will be checked by prettier and black (pep8 quality checks will be done too via flake8 integrated in black). Code quality checks can be configured via the .flake8 file in the projects root, f.e. by adding more exceptions. Commit checks and code formatting is designed to be checked after a failed commit. Therefore you need to stage the changes done by black and/or prettier and correct the code quality remarks done by flake8 manually. If you want to circumvent this behaviour in emergency situations you can delete the pre-commit file in the git directory temporarily or execute the commit with the --no-verify option

> git commit --no-verify

Please do not make use of this too often since it defeats the purpose of uniform code formatting and code quality checks!