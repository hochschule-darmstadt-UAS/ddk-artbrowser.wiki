Requirements
============


- [Introduction](#introduction)
- [User Interaction Concept](#user-interaction-concept)
  - [Homepage](#homepage)
  - [Facets](#facets)
    - [Artworks](#artworks)
  - [Related Artworks](#related-artworks)
  - [Semantic Search](#semantic-search)
- [Requirements specification](#requirements-specification)
  - [Functional Requirements](#functional-requirements)
  - [Non-functional Requirements](#non-functional-requirements)

# Introduction

The DDKArtBrowser is a web application for educating in visual art, fascinating users for paintings, drawings and sculptures. DDKArtBrowser is solely based on linked open data, namely from Wikidata, and Wikimedia Commons, and its source code is open source and licensed under the MIT license.

DDKArtBrowser serves two use cases:

1. Active search: The user wants to retrieve speciﬁc information about visual art, e.g., details about a painting.
2. Browsing: The user has no need for speciﬁc information but wants to be inspired by art, e.g., looking at artworks that fascinate him or her and learn interesting aspects.

With DDKArtBrowser, we pursue the following goals:

1. Learning with fun: The user shall learn new aspects of visual art in a joyful and playful manner.
2. Open Data: All data about visual art shall be from open sources.
3. Serendipity: The user shall discover new aspects of art out of curiosity, without actively searching for it. Also regular users shall be surprised by unexpected findings over and over again. 
4. Usability: The application shall be easy to use, i.e., be simple, consistent and self-explanatory, shall focus on relevant information, have low response time etc.
5. Aesthetics: Corresponding to the domain of visual art, the application shall convey an aesthetic appearance. 
6. Responsive Design: The application shall be usable on various devices, including desktop computers, tablet computers, and smartphones.



# User Interaction Concept

In this section, we introduce the user interaction concept of DDKArtBrowser by presenting some of the pages.


## Homepage

The homepage of DDKArtBrowser provides two prominent elements:

1. A search bar allows actively searching for visual arts. Animated suggestions like “Gogh, Vincent van” invite to start searching.
2. Seven tiles with search facets show suggestions for concrete artworks, iconographies, artists, genres, locations, materials and types. The suggestions are animated and change from time to time.
The home page changes appearance each time the page is visited or re-loaded (background, tiles).


[[files/diagrams/Homepage.png]]
Different appearances of the DDKArtBrowser homepage


## Facets

The following search facets are provided:

1. Artwork: e.g. concrete paintings, drawings, or sculptures
2. Artist: painter or sculptor, e.g. Vincent van Gogh
3. Iconography: Iconographies which describe the content of an artwork
4. Genre: Artistic genres, e.g. Mosaikkunst
5. Location: Places where artworks are exhibited, e.g. Hessische Landesbibliothek Fulda (Fulda)
6. Material: Materials that were used in artworks, e.g. wood
7. Type: Describes the type of an artwork, e.g. paintings, altars, statues 

Each facet has a unique icon which is used consistently throughout the application. 



[[files/diagrams/Search_facets.png]]
Search facets on the homepage


For each facet there are pages with interesting details. For example, on artist pages the birth dates, death dates and links to external art information websites are displayed (if they exist). In the lower part of the pages, artworks are shown which match the facet. E.g. on the page for the genre “Mosaikkunst”, depictions of Mosaikkunst are shown. Sliders allow to show more artworks which do not fit on one page. An animation moves the sliders from time to time. 

[[files/diagrams/Artist_genre_page.png]]
Examples of artist page (Bantzer, Carl) and genre page (Mosaikkunst)


### Artworks

The focus of DDKArtBrowser is on artworks. When selecting an artwork in a facet page, then the respective artwork page is opened. See example in figure below. Depicted is the upper part of the artwork page. The lower part is described below.
The upper part of the artwork page contains a depiction of the artwork itself and metadata. When expanding the image in full-screen mode, a high resolution image is loaded which can be zoomed to inspect details. 
The metadata contains details about the artist, the location, and the inception of the artwork. To focus on the painting itself, more metadata are hidden when opening an artwork page but can be displayed with one click as shown in the following figure. 

[[files/diagrams/Artwork_page.png]]
Example of an artwork page (Virgin of the Rocks by Leonardo da Vinci), upper part


## Related Artworks

At the bottom of an artwork page, related artworks are depicted. Artworks are considered related if they share at least one artist, iconography, genre, location, material or type. 

[[files/diagrams/Related_artworks.png]]
Related artworks (artwork page, lower part)

In different tabs, related artworks for one specific facet can be displayed. The tab “All” which is activated when opening an artwork page combines all facets. When hovering over one of the related artworks (in the example the artwork “Boulevard de Clinchy”), then those tags are highlighted which are shared between both artworks. E.g. the artworks “Vincents Schlafzimmer in Arles” and “Boulevard de Clinchy” are both are oil paintings on canvas and were painted by Vincent van Gogh. So using this feature, different artworks can be compared. 




## Semantic Search

The search bar can be used on all pages of the web application. While the user is typing search terms, search suggestions are displayed, similarly to a Google search. Unlike the Google suggestions, the DDKArtBrowser suggestions are disambiguated semantically and assigned to the search facets. 

[[files/diagrams/Autosuggest.png]]
Search bar with semantic autosuggest when typing “vi…”


In the example, the user is typing the letters “vi…”. Various artworks, artists and iconographies are displayed which contain the letters “vi” (case-insensitive), grouped according to their facet. The matching letters “vi” are highlighted (in green). A sophisticated heuristic ranking selects a limited number (here 10) of suggestions from a potentially very large number of matches. Ranking criteria include:

1. Ranking of artworks and facets: The ranking heuristics include: The more information available for an artwork the higher its rank; the more artworks exist for a facet the higher its rank.
2. Position of match: The ranking heuristics include: Matches at the beginning of the first word are ranked higher than matches at the beginning of another word, which are, again, ranked higher than matches within words.
3. Diversity: More different facets are favored over only one or very few facets, even if their ranking according to criteria (1) and (2) might be lower.


Whenever a user selects an autosuggested term, the respected page is opened immediately. However, the user may continue to refine the search by adding more search criteria. See the following figure.

[[files/diagrams/Multiple_search_conditions.png]]
Multiple search conditions



In the example, the user has specified the search criteria “Gogh, Vincent Van” (artist) and “Öl” (material). If more than one search condition is entered, a search result page is opened that shows artworks which satisfy all search conditions (AND connected search). In the following example all artworks by artist Vincent van Gogh which use the material oil (Öl) are listed.
When the user enters a search string but does not select any suggestion, a full-text search in the labels of all entities is performed. A full-text search may also be refined by additional search criteria. 





# Requirements specification


In this section, we specify requirements formally. 


## Functional Requirements

1. General
	1. DDKArtBrowser shall provide the means to browse from a collection of various different artworks which includes paintings, drawings and sculptures.
	2. The application support one language: shall German
	3. It shall be a responsive Web application to be used on various devices, including desktops, tablet computers and smartphones.
  2. It shall provide the means to browse the collection of artworks through various topics related to the artworks including artists, iconographies, genres, locations, materials used and types.
  3. It shall provide a detailed view of the artwork and additional information about the artwork including the title, artists, iconographies, year of inception, location, genres, materials, types, measurements.
  4. It shall provide suggestions for artworks or other categories related to the artwork for the user.
  5. The user shall be able to search for artworks by typing into a search bar and is given suggestions based on the input. The search bar shall be available from all pages.
      1. The search engine shall give suggestions determined by the input given by the user.
      2. The suggestions shall be classified into different categories (artwork, artist, iconography, genre, location, material and type)
      3. When the user clicked on a suggestion and the suggestion is an artwork, the user shall be redirected to the artwork page.
      4. When the user clicked on a suggestion and the suggestion is not an artwork, a chip containing the term of the suggestion will be added to the search bar and the user shall be redirected to the corresponding page.
      5. When the user performs a search of the term without clicking any suggestion, a chip containing the term will be added to the search bar and the user shall be redirected to the result page.
      6. When multiple chips are present, and AND connected search shall be performed.
      7. The user shall be able to perform a wildcard search.
   6. The user shall be able to navigate to the homepage and impressum using a drop down menu on all pages.
2. Homepage
   1. The user shall be able to browse through different suggestions for artworks classified in different categories.
      1. When the user clicked on a suggestion, they should be redirected to a page detailing the suggestion.
      2. The suggestions in every category shall change regularly (e.g., every 10 seconds). The timer resets when the user manually slide the suggestion.
3. Artwork page
   1. The user shall be able to inspect an image of the artwork along with its metadata.
      1. The image of the topic is the focal point of the page.
      2. When clicked the image is enlarged and covers the whole page.
      3. When enlarged the image can be zoomed in or out with buttons or scroll.
      4. The metadata is shown at the bottom of the image.
      5. Metadata with its own page are presented as hyperlinks, which shall redirect the user to the page.
   2. The user shall be able to browse through different suggestions of artworks related to the artwork described by the page.
      1. The suggestions are classified into different categories.
      2. The suggestions are strictly related to the artwork.
      3. The suggestions inside a category are sorted by the amount of relations they have with the artwork.
      4. The relations of the suggested artworks with the artwork are shown and highlighted below the suggested artwork.
4. Iconography page
   1. The user shall be able to see the hierachy of an iconography
      1. At the beginning only parent icongraphies are shown
      2. If the user wants to see the child icongraphies "more" can be clicked to to display the child hierachy
      3. The user can click on elements of the displayed hierachy to navigate to another iconography page
   2. The user shall be able to view artworks related to the iconography
      1. One tab displays all related artworks of the current iconography (e.g. 12A2)
      2. The other one shows all related artworks which are sub-iconographies (e.g. 12A24)

5. Pages for other categories
   1. The user shall be able to inspect an image depicting the topic along with its metadata.
      1. The metadata is shown at the left side of the image.
      2. Metadata with its own page are presented as hyperlinks, which should redirect the user to the page.
   2. The user shall be able to browse through artworks related to the topic.
6. Search Result Page
   1. The user shall be able to browse through different artworks related to the term or chips submitted.
      1. When the user clicked on a suggestion, they will be redirected to a page containing the particular topic.
7. Impressum
   1. Discloses information about the publisher of that website.



## Non-functional Requirements

1. The response time shall be less than one second for all user interactions with a state-of-the-art network connection.
2. The user shall be able to easily recognize the components and functionality of the web application.
2. The user should be able to receive the suggestions on the search bar within a reasonable amount of time.
3. The metadata should be presented in a clear and readable format.
