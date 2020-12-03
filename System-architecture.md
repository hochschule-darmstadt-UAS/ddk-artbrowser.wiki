System architecture
===================


- [System architecture](#system-architecture)
- [Introduction](#introduction)
- [Architecture Overview](#architecture-overview)
  - [Linked Open Data Source](#linked-open-data-source)
  - [Data Model](#data-model)
  - [Data Modeling Considerations](#data-modeling-considerations)
- [Backend](#backend)
  - [Elasticsearch](#elasticsearch)
  - [ETL scripts](#etl-scripts)
    - [Overview of the ETL process](#overview-of-the-etl-process)
    - [run_etl.sh](#run_etlsh)
    - [run_update_production.sh](#run_update_productionsh)
    - [data_extraction_statistics.sh](#data_extraction_statisticssh)
    - [Data extraction](#data-extraction)
    - [Data enhancement: Ranking and merging intermediate JSON files](#data-enhancement-ranking-and-merging-intermediate-json-files)
      - [Ranking](#ranking)
      - [YouTube video addition](#youtube-video-addition)
      - [Split languages](#split-languages)
    - [Upload to an Elasticsearch index](#upload-to-an-elasticsearch-index)
  - [Docker Elasticsearch](#docker-elasticsearch)
    - [Dockerfile](#dockerfile)
    - [Running the Elasticsearch container](#running-the-elasticsearch-container)
- [Frontend: Online Web Application](#frontend-online-web-application)
  - [Webserver](#webserver)
  - [Angular](#angular)
  - [Routing](#routing)
  - [Typescript interfaces](#typescript-interfaces)
  - [Data service](#data-service)
  - [Components](#components)
- [Implementation of specific features](#implementation-of-specific-features)
  - [Wikipedia abstracts](#wikipedia-abstracts)
    - [Backend](#backend-1)
    - [Frontend](#frontend)
  - [Youtube Videos](#youtube-videos)
    - [Backend](#backend-2)
    - [Frontend](#frontend-1)
- [Usage Analytics](#usage-analytics)
  - [Accessing the statistics](#accessing-the-statistics)
  - [Frontend Implementation](#frontend-implementation)
- [Appendix](#appendix)
  - [Comparison between Pywikibot framework (Python) and Wikimedia-API (especially wikidata and wikipedia) / Reason to switch to Wikimedia-API](#comparison-between-pywikibot-framework-python-and-wikimedia-api-especially-wikidata-and-wikipedia--reason-to-switch-to-wikimedia-api)
    - [Use case](#use-case)
    - [Our Pywikibot and Wikimedia-API experience so far](#our-pywikibot-and-wikimedia-api-experience-so-far)
    - [Conclusion](#conclusion)

# Introduction

The openArtBrowser is a web application for educating in visual art, fascinating users for paintings, drawings and sculptures.
This document describes the system architecture.

# Architecture Overview

The software architecture of openArtBrowser consists of the online web application and an offline batch.  

[[files/diagrams/Software_architecture.png]]
Software architecture of openArtBrowser

The online web application is designed as a two-layer architecture with the presentation and application logic being implemented in HTML / CSS / TypeScript using the Angular web application framework. The datastore is implemented using the search engine Elasticsearch. Queries to the datastore are executed very fast within a few milliseconds.

The offline batch implements a semantic ETL (extract, transform, load) process. In this process, relevant data is extracted from the knowledge base (Wikidata, Wikipedia), is semantically enriched and transformed so that it can be loaded into the datastore (Elasticsearch). The offline batch process is started regularly (weekly every monday 0:00) and executes for about six hours. The relatively poor performance from before (where it took around 6 days) has been fixed by switching over from the Pywikibot over to the Wikimedia APIs (Wikidata, Wikipedia, etc.). 

Semantic ETL is implemented with the Python programming language. For extracting relevant data from Wikidata, the Wikidata wbgetentities API is used. Extraction is based on the data model as depicted below. 

Data cleansing is an important part of the extraction process. Since Wikidata attributes are not statically typed and Wikidata is crowdsourced, the quality of entries varies considerably. During the extraction process, a syntactic quality check is performed and data entries which do not conform to the expected data types are omitted. For example, references from artworks to artists which are no proper Wikidata links are omitted. The same applies for inception dates which are no integer numbers. Extracted data is stored as JSON files.

Semantic enrichment means adding value to the raw data. This includes computing custom ranks of artworks and all facets. All ranks are normalized to values between 0 and 1 and get evenly distributed, so that the median always gets the rank 0.5. This enables comparing the ranks of artworks, artists, movements, genres, motifs, etc. Semantic enrichment also includes adding data from other sources, e.g., Wikipedia, Youtube, Iconclass, etc. 

Transformation means storing the arts data in a format required by the datastore (Elasticsearch) and the angular frontend. In this case, this is a JSON format which reflects the data model. Associations between entities are represented as arrays of Wikidata IDs (e. g. Q12418).

Finally, loading is the step of updating the Elasticsearch index with newly extracted data. This is done using the Elasticsearch API which ensures continuous operation of the web application. 


 
## Linked Open Data Source

All data displayed in openArtBrowser is open source. All metadata stems from Wikidata and Wikipedia. Wikidata is a collaboratively edited knowledge base hosted by the Wikimedia Foundation which is used, e.g., by Wikipedia. All images are hosted at Wikimedia Commons under a Creative Commons License. 

Wikidata is a knowledge base (a.k.a. knowledge graph, ontology) that can be read and edited by both humans and machines. It stores topics, concepts or objects, their attributes and relationships. See the following figure showing the first page of the Wikidata entry for Mona Lisa.

[[files/diagrams/Wikidata_Mona_Lisa.png]]
Wikidata entry for Mona Lisa

Every Wikidata entry has a unique identifier (here Q12418) and a label in various languages. All information is stored as key-value-pairs where keys are pre-defined properties, e.g. creator (P170), and values are either references to other Wikidata items, e.g., Leonardo da Vinci (Q762), or literals like a concrete birth date.

Wikidata is rich in information, both in terms of number of items and number of attributes for each item. The entry for Mona Lisa contains more than 200 attributes, including all links to Wikipedia pages about Mona Lisa. 
From Wikidata, we extract the following entities (current status of the data extraction from 04.06.2020):

- 214.833 artworks, e.g., Mona Lisa (source Elasticsearch: https://openartbrowser.org/api/de/_count?q=type:artwork)
- 30.048 motifs, e.g., mountains (source Elasticsearch: https://openartbrowser.org/api/de/_count?q=type:motif)
- 22.074, e.g., Leonardo da Vinci (source Elasticsearch: https://openartbrowser.org/api/de/_count?q=type:artist)
- 8.624 locations, e.g., Louvre Museum (source Elasticsearch: https://openartbrowser.org/api/de/_count?q=type:location)
- 781 materials, e.g., oil paint (source Elasticsearch: https://openartbrowser.org/api/de/_count?q=type:material)
- 319 genres, e.g., portrait (source https://openartbrowser.org/api/de/_count?q=type:material)
- 297 movements, e.g., Renaissance (source https://openartbrowser.org/api/de/_count?q=type:movement)


## Data Model

For those entities, we selected attributes of interest. The following figure shows the data model of ddkArtBrowser, i.e., all entities, their attributes and associations as a UML class diagram. 

[[files/diagrams/ddkArtBrowserUML.png]]

Data model

The central entity is artwork with subtypes painting, drawing and sculpture. All entities have an id, a label and optionally a description. Different entities have different other optional attributes, e.g., height and width for an artwork, date_of_birth and date_of_death for an artist, latitude and longitude (lat, lon) for a location, etc. The central entity artwork is associated with the entities material, genre, movement, artist, location, and motif. 

With the multilanguage feature this data model stays the same but there is a different index for each language defined on the Elasticsearch server.

Recent additions (status 04.06.2020) include the attributes height_unit, width_unit, length_unit and diameter_unit, unit_symbol as well as main_subjects for the the artworks.

## Data Modeling Considerations
How did we select those entities and their attributes out of hundreds of entities and attributes provided in Wikidata? This was the result of a lengthy process inspecting the data provided. We used the following selection criteria.

- Requirements: Entities and attributes were selected which were deemed relevant for meeting the requirements of an art browser, i.e., information which is interesting to users. For example, information about artists and their backgrounds is certainly interesting. Also interesting is information about motifs depicted. Information we omitted were, e.g., the inventory number of artworks, the course of death of artists, the director / manager of museums, etc. Such attributes were not deemed relevant.
- Quality: We carefully checked the quality of data provided for certain attributes since the quality of crowdsourced data may vary considerably. 	
For example, we observed the “instance of” and “subclass of” relationships of motifs. These attributes allow to model hierarchies of broader and narrower terms. This could potentially be useful. Users of openArtBrowser could, e.g., search for a motif “animal” and find artworks which are tagged with motifs “dog”, “cow”, “horse” etc. (but not explicitly tagged “animal”). 	
However, we decided not to include this feature in openArtBrowser. The reason being that, due to a lack of agreed modelling guidelines, “instance of” and “subclass of” relationships are used inconsistently, nearly arbitrarily by the Wikidata community.	
If we had blindly included hierarchical search according to the “instance of” and “subclass of” relationships, the search for motif “animal” would have also resulted in artworks that are tagged with motif “wife”. Why is this the case? This is because in Wikidata, the following relationship chain is modelled: wife is subclass of woman, is subclass of female, is subclass of Homo sapiens, is subclass of omnivore, is subclass of animal.  
- Quantity: We also took into consideration, how frequently certain attributes are being tagged in Wikidata. For example, the Attribute “Iconclass notation” of artworks is relevant for expert users of openArtBrowser, since it indicates the iconography of artworks. The data quality is also good. Insofar, iconography would be a candidate for another facet. However, Iconclass notation is so rarely tagged so that it would be frustrating for a user to select this facet and then being able to navigate to only one or two other artworks. 

It is worth noting that all three criteria, requirements, quality and quantity, may vary over time. Therefore, adapting the data model should be considered regularly. 

# Backend

## Elasticsearch
Elasticsearch is a query engine for document-based data, which can be accessed via REST API and supports near real-time full text search. The data entries in Elasticsearch are called documents. Documents contain a JSON object and can be indexed by Elasticsearch. Documents have to be part of an index, which is a collection of documents. Because documents are not forced to have a specific set of attributes, queries across different categories of documents can be written (e.g. a query that searches for a string and can contain results of type artist, artwork, genre or any other documents).

The Elasticsearch instance for the openArtBrowser project, is hosted under http://openartbrowser.org/. It contains an index for each language which can be accessed by their languagecode defined in the [languageconfig.csv](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/etl/shared/languageconfig.csv). In order to store the source data from wikidata in this index, the data is preprocessed to JSON format using python ~~and node.js~~ scripts.

## ETL scripts

### Overview of the ETL process
This BPMN-diagram describes the  dataflow in the ETL process from data extraction to data transformation to uploading the generated data to the Elasticsearch server.

[[files/diagrams/openartbrowser_dataflow_02072020.png]]
[open ETL data flow](https://raw.githubusercontent.com/wiki/hochschule-darmstadt/openartbrowser/files/diagrams/openartbrowser_dataflow_02072020.png)

### run_etl.sh

The [run_etl.sh](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/etl/scripts/run_etl.sh) script is executed by a cronjob on the staging server it is executed every monday at 0:00. It sends automatic reports to our slack channel if an error occured in any script. If you want to run the etl process this is the script you have to execute. In the following sections, details of the ETL process are described. These are only of interest if you want to execute specific parts of the ETL process.

### run_update_production.sh

The production server openartbrowser.org doesn't run the script automatic like the staging server. To update the production server another script is used which is called run_update_production.sh. It gets the latest crawled data from the staging server with wget:
> wget -4 http://cai-artbrowserstaging.fbi.h-da.de/crawler_output.tar.gz

Then it executes just the elasticsearch_helper script to create the indices.

The script is logged to the crawler logger channel in the openartbrowser slack.

It is mandatory to import the slack credentials into the openartbrowser/etl/tokens directory, otherwise the logging won't work.
The credentials are located in the nextcloud folder documents/Implementation/crawler_log_slack_credentials.

### data_extraction_statistics.sh

This script extracts information which is used in the ETL measurement spreadsheets on the nextcloud documents/Implementation/etl_measurements.

### Data extraction

When everything is installed and configured correctly you should be able to execute the data extraction for the openartbrowser:

```bash
cd /openartbrowser/etl
python3 data_extraction/get_wikidata_items.py
python3 data_extraction/get_wikipedia_extracts.py
```

Be sure to execute this script from the directory where the user-config.py is in. Otherwise the script will not execute correctly.
This function generates all intermediate files which are used for the next steps (as *.json and *.csv). An overview which files this function generates can be found in the diagram [ETL process overview](#overview-of-the-etl-process).

This step consumes some time. The last time this data extraction took around 6 hours.

### Data enhancement: Ranking and merging intermediate JSON files

#### Ranking

Ranking is an important feature to retrieve relevant result on searches and display of entities. It is performed as part of the ETL process. 
Ranking is performed according the following heuristics:

- **Ranking of artworks**: The more metadata is available for a concrete artwork the more versatile is its display in openArtBrowser and, hence, the higher its rank
- **Ranking of persons, locations, motifs, movements, genres, and materials**: the heuristic is: the more artworks are available for a concrete entity, the more important it is and, hence, the higher its rank. 


Two kinds of numeric ranks are computed and stored in every entity during the ETL process:

**Absolute rank**: This is an integer number > 0 which counts occurrences. For artworks, it counts the number of metadata entries available and stores it in the attribute absolute_rank. 

Example of a concrete artwork: Label in 3 languages, description in 2 languages, Wikipedia abstract in 2 languages, 1 creator, 1 movement, 1 location, 10 motifs -> absolute_rank = 3+2+2+1+1+1+10 = 20. 

Fine-tuning is possible, e.g., boosting Wikipedia abstracts with a factor 3 since an artwork is considered important if there exists a Wikipedia article about it.

For persons, locations, motifs, movements, genres, and materials, the absolute rank counts the number of artworks connected to a concrete entity.

**Relative rank**: This the normalization of the absolute rank as a floating point number between 0 and 1. For this, all entities of one type (i.e., artwork, person, location, motif, movement, genre, and material) are sorted ascending according to their absolute ranks. The relative ranks are distributed evenly according to the sort result and stored in the attribute relative_rank.

Example: consider 100 genres with absolute ranks 1, 2, 2, 5, 9, .... , 464, 10.243 . Then the relative ranks of the entities in this order are: 0.01, 0.02, 0.03, 0.04, 0.05, ...., 0.99, 1.00 . 

Rationale: The relative rank is used for all rankings in openArtBrowser (semantic autosuggest, selection and order of artworks, etc.). The ranks between different entities (e.g., artworks, movements, and genres in the semantic autosuggest feature) can be compared against each other. A rank of 0.5 always denotes the median of all entities of a certain type. 


The ranking logic is implemented in Python.
Ranking is performed before loading the art data into the Elasticsearch server. 
To start the ranking process, you only have to execute the ranking.py. You can see the execution order on the [ETL process overview](#overview-of-the-etl-process).

When all JSONs have been generated, they are merged with the following jq command:
> jq -s '[.[][]]' *_rank.json > art_ontology.json

The resulting file art_ontology_**languagecode**.json can now be used to import the JSON-objects as documents into an Elasticsearch index. 


#### YouTube video addition
The embed links are added to art_ontology.json with add_youtube_videos.py. An optional check against the YouTube API to detect broken links can be triggered by using the -c flag when calling the script. An API access key provided in google_dev_key.txt inside the data_enhancement folder is needed to do this check. Broken IDs will be logged to a file.

#### Split languages
For the multilanguage feature the art_ontology.json contains all given language attributes (e. g. label_en, label_de etc.) which have to be splitted. The split_languages.py script uses the art_ontology.json which is splitted into different art_ontology_**languagecode**.json files. These files are uploaded to the Elasticsearch server.


### Upload to an Elasticsearch index
To upload the crawled and processed data you have to use the elasticsearch_helper.py script. On the server you can call:

```bash
python3 elasticsearch_helper.py
```

This will create an index for each language in the [languageconfig.csv](https://github.com/hochschule-darmstadt/openartbrowser/blob/master/scripts/languageconfig.csv).

1. Create all **languagecode**_new indices
2. Swap all **languagecode** to **languagecode**_old (backup index) and **languagecode**_new to **languagecode**
3. Check if the art_ontology_**languagecode**.json file object count equals the documentcount in index **languagecode**

If you want to apply the backup check the elasticsearch_helper.py main function there is described how you can achieve this.

Everything else is documented well in the script itself.

Uploading the generated art_ontology_**languagecode**.json to the Elasticsearch server is currently the last step in the ETL process.

## Docker Elasticsearch
The Dockerfile `etl/Dockerfile` provided by the repository can be used to run a local Elasticsearch instance inside a docker container. The whole building and running process can be done by running the `etl/docker_elastic.sh` or `etl/docker_elastic.bat` on Windows (The shell script doesn't work correctly in the git bash)
script. 

### Dockerfile
The dockerfile defines a multi-staging build process that more or less reproduces the ETL process.
Therefore the first stage runs the `get_wikidata_items.py` script in development mode.
```dockerfile
FROM python:3 as Wikicrawler

WORKDIR /app

# The pythonpath is needed for package/module imports
ENV PYTHONPATH "${PYTHONPATH}:/app"

RUN pip install pywikibot

#copy necessary files
COPY ["./data_extraction/", "/app/data_extraction"]
COPY ["./user-config.py", "/app"]
COPY ["./shared/", "/app/shared"]

# run ArtOntologyCrawler in development mode
RUN ["python", "/app/data_extraction/art_ontology_crawler.py", "-d"]
RUN ["python", "/app/data_extraction/get_wikipedia_extracts.py"]
``` 
The option **-d** can be used to set the development mode and the limit of artworks that are crawled. If no value is passed the default value of 2 will be used. Example: `RUN ["python", "/app/art_ontology_crawler.py", "-d", "5"]` would set the crawler limit to 5. Some issues might occur during the crawling process in which certain *.json files are not build properly (e. g. artwork.json). Setting the crawler limit higher has helped in those cases previously.
In the end the csv- and json-files, which are generated by the crawler, are moved to the *crawler_output* directory. From there they will be copied to the next stage.

The next stage is called "merge_files". The *.json files created in the previous stage are copied from the previous stage, ranked and merged into one big file named "art_ontology.json"

```dockerfile
FROM stedolan/jq:latest as merge_files

WORKDIR /app

# get files from previous stage
COPY --from=data_enhancement /app/crawler_output/intermediate_files/json/ /app/

RUN jq -s '[.[][]]' *_rank.json > art_ontology.json

```
Eventually this stage generates the `art_ontology.json` that will be used by the next stage.

The fourth stage is called `post_data_ranking` and expects the `art_ontology.json` as input. Two main operations are done in this stage: relevant youtube data is merged into the `art_ontology.json` file via add_youtube_videos.py and the *.json file itself is split into our supported languages (f.e. `art_ontology_en.json`) as a preperation step to create the Elasticsearch indices. Therefore those generated languages files are transported to the root directory afterwards to reduce workload for the elasticsearch_helper.py

```dockerfile
FROM python:3 as post_data_ranking
ENV PYTHONPATH "${PYTHONPATH}:/app"

WORKDIR /app

# copy necessary files
COPY --from=merge_files /app/art_ontology.json/ /app/crawler_output/

COPY ["./data_enhancement/", "/app/data_enhancement/"]
COPY --from=Wikicrawler /app/languageconfig.csv/ /app/

COPY ["./upload_to_elasticsearch/", "/app/upload_to_elasticsearch/"]

RUN pip install elasticsearch requests simplejson ijson

RUN ["python", "data_enhancement/add_youtube_videos.py"]
RUN ["python", "data_enhancement/split_languages.py"]

# art_ontology.json is moved to /root because elasticsearch_helper.py 
# expects the json file in the home directory
COPY ["./crawler_output/", "/root/crawler_output/"]
```

The final stage builds the actual Elasticsearch docker container that can be run afterwards.
The image itself is build upon the official Elasticsearch docker image, which itself is build upon CentOS.
In the first step the needed python requirements are installed, the Elasticsearch configuration `server_elasticsearch.yml` is copied from the repository into the container as well as the directories that are required by this configuration. 
In the end all the scripts from `etl/upload_to_elasticsearch` are copied from the repository into the containers working directory. These scripts will be used to load the data created from `post_data_ranking` into the 
elasticsearch service. The execution of those scripts are not explicitely done via the dockerfile, but are instead executed within the shell script `docker_elastic.sh`, which you should use instead of manually executing the dockerfile 

```dockerfile
FROM docker.elastic.co/elasticsearch/elasticsearch:7.4.2
ENV PYTHONPATH "${PYTHONPATH}:/app"

WORKDIR /app

RUN yum update -y && \
    yum install -y https://repo.ius.io/ius-release-el7.rpm && \
    yum install -y python36u python36u-pip
	
RUN python --version

RUN pip3 install elasticsearch ijson requests

RUN mkdir /var/log/elasticsearch && \
    mkdir /var/lib/elasticsearch && \
    chown elasticsearch:elasticsearch /var/log/elasticsearch && \
    chown elasticsearch:elasticsearch /var/lib/elasticsearch

# copy elasticsearch config from repo into docker container
COPY --chown=elasticsearch:elasticsearch elasticsearch.yml /usr/share/elasticsearch/config/

#copy other necessary files
COPY --from=post_data_ranking /app/crawler_output/ /app/crawler_output/
COPY ["./shared/", "/app/shared"]
COPY ["./upload_to_elasticsearch/", "/app/upload_to_elasticsearch/"]

RUN ls -lah /app
RUN ls -lah /app/upload_to_elasticsearch
```

### Running the Elasticsearch container
To run the Elasticsearch container simply run: 
```bash 
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --name "elastic-dev" elastic-dev
```
This runs the Elasticsearch server as a single-node instance, exposes the API ports 9200 and 9300 to the host machine, and names the container *elastic-dev*. As soon as the Elasticsearch server successfully started you can run the `elasticsearch_helper.py` script inside the docker container to load the data into Elasticsearch: 
```bash 
docker exec elastic-dev python3 /app/upload_to_elasticsearch/elasticsearch_helper.py /app/crawler_output/art_ontology.json
```

Like mentioned previously all these steps are also done by the `docker_elastic.sh` script and therefore there is no need to do this manually all the time.

After newly building the container, there is a possibility that an old instance is still running. This instance will killed by the script as well. Alternatively this can be done by running `docker rm -f elastic-dev`.



# Frontend: Online Web Application

## Webserver
The openartbrowser is being served by an [nginx webserver](https://www.nginx.com/).
To serve the page via https an certificate is being obtained from [lets encrypt](https://letsencrypt.org) using the [certbot software](https://certbot.eff.org/).
To automate this a cronjob is configured for the root user:

`0 0 * * 0 certbot renew`

We serve the different languages of the application from subdirectories under the document root (eg. /de/, /en/, /fr/). If the webserver does not find the language the user tires to acces (eg. /jp/) a redirect to the english version is being done:

```
location ~ ^/([a-z][a-z])/ {
    try_files $uri $uri/ /$1/index.html @redirect;
}

location @redirect {
    return 301 " /en";
}

location / {
    # First attempt to serve request as file, then
    # as directory, then fall back to displaying a 404.
    try_files $uri $uri/ /index.html;
}
```

The initial redirect from the base path (/) to a language specific version is being done via a script block in the index.html file in the document root.

```
try{
    var language = navigator.language || navigator.userLanguage;
    if(!language) language = 'en';
    language = language.toLowerCase().split('-')[0];

    var protocol = window.location.protocol;
    if(!protocol) protocol = 'https:';

    var redirectURL = protocol + '//' + window.location.hostname + "/" + language;
    if(window.location.pathname) redirectURL += window.location.pathname;

    window.location.href = redirectURL;
}catch(ex){
    window.location.href.replace('https://' + window.location.hostname + "/en/");
}
```

The webserver accepts calls to an /api/ endpoint and maps them via [reverse proxying](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) to our [elasticserach backend](#Elasticsearch).

```
location ~ /api/([a-z][a-z])/_search{
    proxy_pass http://localhost:9200/$1/_search$is_args$args;
}
```

## Angular
Angular is a client-side framework for developing web applications and is based on typescript. We use Angular to create the content of our pages dynamically and share functionality between our pages. 

The web page will be deployed under http://openartbrowser.org/. During development, the Angular server has to be started on localhost.

To start Angular on localhost:
* download and install [Node.js](https://nodejs.org/en/). 
* open a terminal and install Angular CLI globally: **npm install -g @angular/cli**
* navigate to project files, then type: **ng serve**
* open a webbrowser and open URL **localhost:4200**. 

## Routing



| Route                 | Content                                                                                                                |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| /                     | start page of the app, containing search field and links to artworks or other entities                                 |
| /about                | Contains legal information about the page                                                                              |
| /artwork/:artworkId   | Detail page of an artwork, containing information about the artwork and list of related artworks                       |
| /artist/:artistId     | Detail page of an artist, containing artist information and a list of the artists artworks.                            |
| /genre/:genreId       | Detail page of a genre, containing genre information and list of related artworks.                                     |
| /location/:locationId | Detail page of a location, containing location information and list of artworks in this location.                      |
| /material/:materialId | Detail page of a material, containing material information and a list of the related artworks.                         |
| /movement/:movementId | Detail page of a movement, containing movement information, list of the related artists, list of the related artworks. |
| /motif/:motifId       | Detail page of a motif, containing motif information and list of artworks depicting this.                              |
| /search/\<TBD>         | Result page for complex queries                                                                                        |


## Typescript interfaces
All types extend the entity type: 

```
export interface Entity {
 id: string;
 label?: string;
 description?: string;
 image?: string;
 type: string;
}
```

Example artist:

```
export interface Artist extends Entity {
 gender?: 'male' | 'female';
 date_of_birth?: number;
 date_of_death?: number;
 place_of_birth?: string;
 place_of_death?: string;
 citizenship?: string;
 movements: Partial<Movement>[];
 influenced_by: Partial<Artist>[];
 type: 'artist';
}
```
 
## Data service
* can be used to fetch data from the database
* can be injected into every component where it is required
* offers the following methods:
  * ```findById(id:string, enrich:boolean = true) : Entity```. A general method to get an entity from our database. second parameter defines, whether referenced entities in the target entity should be loaded as well.
  * for each entity type a method to find related artworks to that type. E.g. ```findArtworksByArtists(artistIds: string[ ]) : Artwork [ ]```
  * ```findEntitiesByLabelText(text: string) : Entity [ ]```. A method which takes the user search input and generates a list of search suggestions. 
  * ```findTopEntitiesByType(type: ‘artist’ | ‘artwork’ | ‘location’ | ‘object’ | ‘material’ | ‘genre’ | ‘movement’)```. A method which returns the 20 entities of the selected type with the highest score. Will be used to fetch suggestions in the home component.
  * ```findArtworksByCategories(categories: string [[ ]])  e.g., [[‘movement’, ‘Q234’], [‘material’, Q98788]]```  → AND connected search, i.e., Elasticsearch MUST query. 

Remark about working with Elasticsearch: Because Elasticsearch is document-oriented, when retrieving an entity from the server, we have to send multiple requests in order to also retrieve information (other than id) about entities the target entity is related to. If no additional information should be retrieved, set enrich parameter of findById to false.

## Components

* **AboutComponent**: 
  * contains legal information about the artbrowser project

* **AppComponent**:
  * root component
  * subcomponents: Header, Footer
  * contains router outlet which injects one of the following components based on selected URL (AboutComponent, ArtworkComponent, ArtistComponent, GenreComponent, MaterialComponent, MovementComponent, LocationComponent, MotifComponent )

* **FooterComponent**:
  * defines the footer appearance

* **HeaderComponent**:
  * defines the header appearance
  * subcomponents: SearchComponent

* **HomeComponent**: 
  * start page of the application
  * offers search functionality
  * displays a list of the categories(artist, location, material, movement, genre, motif)
  * uses data service method ‘findTopEntitiesByType’ to fetch suggestions for categories
  * subcomponents: SearchComponent

* **SearchComponent**:
  * contains search field with list entity suggestions if search field is active 
  * if user input changes, the suggestions are updated 
  * when a suggestion is clicked, we redirect to the detail page of clicked entity 
  * suggestions can be added as filters to the search 
  * when the submit button is clicked, we redirect to a page containing the search results 
  * takes an input parameter ‘mode’, being either ‘header’ or ‘home’. This allows us to apply different styling rules for both modes.
  * max 10 suggestions are shown at any time
  * suggestions are a mix of all of our categories (Artwork, Artist, …)
  * results are grouped by category (artwork results, then artist results,...)
  * results to display are chosen based on rank of the result, position of the search term inside the result, length of the result, mix of different categories
  * search term is highlighted within search results

* **SliderComponent**:
  * displays a variable number of artworks
  * takes a heading and an array of entities as input parameters
  * contains a sliderItem for each entity
  * should be able to be filled with other entities than artworks aswell, if the need arises

* **SliderItemComponent**:
  * an item of the slider component
  * shows the image of the related entity
  * on click leads to the corresponding detail page
  * on hover should display meta data about the entity

* A **specific component** for each of the following entities:
  * **ArtworkComponent**, **ArtistComponent**, **GenreComponent**, **MaterialComponent**, **MovementComponent**, **LocationComponent**, **MotifComponent**
  * use data service to fetch entity and related artwork data from Elasticsearch
  * display entity meta data, such as name, description, image,etc
  * subcomponents: SliderComponent.

Example component tree, for the artist page:
* AppComponent
  * HeaderComponent
    * SearchComponent
  * ArtistComponent
    * SliderComponent
      * SliderItemComponent
      * SliderItemComponent
      * SliderItemComponent
      * ...
  * FooterComponent

# Implementation of specific features


## Wikipedia abstracts
The purpose of the the Wikipedia abstract-feature is to give more information about the displayed content to the user. For each artist, artwork, movement or genre there is a lot of background knowledge available on Wikipedia. Conveniently for each piece of the wikidata-dataset there are so called sitelinks to their Wikipedia site given if there is one. Each Wikipedia article has a short form which they call 'extract'. This short form is requestable over their API. We call this part the 'abstract', because it preempts a part of the article and has, most of the time, a lot of general information in it.

### Backend 
You can extract the abstract using the wikipedia query API which gives you a JSON object. Therefore you need the sitelink to the localized wikipedia page as well as a page ID.

### Frontend 
The `Entity` object has attributes `abstract` and `wikipediaLink`. These get filled in automatically when fetching data, no changes needed. Secondly each of the pages artwork, artist, movement and genre has to add in elements to display the abstract. This happens in the 'More' section of the page.

[[files/features/abstractArtist.png]]
[[files/features/abstractArtwork.png]]

## Youtube Videos

### Backend 
Videos are collected manually inside `youtube_videos.csv` file inside the `etl/data_enhancement` folder. The attributes needed are the the id of the video (eg. `youtube.com/watch?v=**dQw4w9WgXcQ**`), the entity's QID and the video title (optional). The video information is added to the extracted data in `etl/add_youtube_videos.py`.

### Frontend 

Videos are displayed for Artworks (max. 3), Artist (max. 2) and Movement (max. 2). An icon next to the More Tab shows whether one or multiple videos are available.


The Frontend for the Youtube Videos consists of the Video Component. The videos are loaded in the html (`video.component.html`) section via an iframe. The iframe uses as `src` the `safUrl` tag that is defined in the typescript file (`video.component.ts`) in order to safely baypass Angular's Cross Site Scripting protection.
To check whether videos are still existing and to prevent broken video links the method `validateVideoExists` loads the video's preview picture, which can be used to validate the existence of the video. If a broken video is found, it will not be displayed. 

# Usage Analytics
This project uses [Matomo](https://github.com/matomo-org/matomo) as usage analytics service. It is runs inside a docker container on the productive server and can be reached via this URL: https://openartbrowser.org/api/analytics/ 
It tracks the visited sites, the usage of some specific actions and the search terms of the users.

## Accessing the statistics
The [dashboard](https://openartbrowser.org/api/analytics/index.php) can be used to view the usage statistics. Credentials are stored on the projects private cloud storage. Make sure to select "Openartbrowser" as property since statistics are also tracked on the staging server.

## Frontend Implementation
The [Angulartics2 module](https://github.com/angulartics/angulartics2) is used in the frontend to track user actions and send it to the server. It is initialized inside the `analytics` component. Site usages are tracked automatically by the plugin by listening to router events. Tracking of actions and search requests has to be triggered in the relevant components ([Guide](https://github.com/angulartics/angulartics2#tracking-events-in-the-code)).

# Appendix

## Comparison between Pywikibot framework (Python) and Wikimedia-API (especially wikidata and wikipedia) / Reason to switch to Wikimedia-API

### Use case
The openArtBrowser first used the Pywikibot framework to extract data about artworks (drawings, sculptures and paintings) and referenced entities like movements, motifs etc. To achieve this we first query the Wikidata-SPARQL endpoint and get e. g. all QIDs which are subclass_of (P279) painting (Q3305213) with a transitive closure:
```
SELECT DISTINCT
?item
WHERE {
    ?cls wdt:P279* wd:Q3305213 .
    ?item wdt:P31 ?cls;
    wdt:P18 ?image .
}
```
When we got the drawings, sculptures and paintings ids we load the wikidata entities at this point either with the Pywikibot framework or the Wikimedia-API.

### Our Pywikibot and Wikimedia-API experience so far

|Pywikibot|Wikimedia-API|
|---|---|
|For loading multiple sites at once we didn't find a solution (we tried using the PreloadingPageGenerator wrapping WikidataSPARQLPageGenerator)| The Wikidata-API wbgetentities module provides the parameter "ids" which can take up to 50 values (see https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities) which is easy to use with Pythons request library. |
|Loading specific attributes from referenced items seems to increase the runtime. The called functions don't indicate that these calls may be costly for performance e. g. `clm_dict["P17"][0].getTarget().get()["labels"]["en"]`. The get-function loads the complete item instead of just the label which seems to be another API-call.|The Wikidata-API responses only hold the QIDs as references. We later resolve them to their label which means less network traffic. |
|We found no option to filter the pages yielded by the page generator|The Wikidata-API provides parameters like sites, languages, sitefilter which are really useful in our use case. Less requests sent over the network results in better performance. |
| Pywikibot provides important classes like WDTime which are necessary to process time values | The Wikimedia-API just returns the raw time strings e. g. `+2007-12-24T18:21Z` but we still can use the WDTime class within our solution |
|Overall with increasing item size for the wikidata items we extracted the Pywikibot framework's performance decreased very badly. From our first measurement last year (31.10.19) the extraction took nearly 2 days for around 166.000 items. This increased due to new attributes extracted and wikipedia abstracts to nearly 6-7 days of runtime for around 275.000 items (Last measurement from 01.05.20).|Two weeks ago (mid May 2020) we finished implementing using the Wikimedia-API for our purpose. Not only we were able to use the features mentioned above we also decreased the runtime to around 6 hours for the same wikidata items + wikipedia extracts. |

### Conclusion
The implementation of a solution with the Wikimedia-API showed which parts of the Pywikibot implementation may decreased the overall performance and also showed which features may be missing (because we were unable to find them or they are actually missing) for our use case within Pywikibot.
