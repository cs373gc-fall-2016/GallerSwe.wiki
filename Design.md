#Artsnob API
The REST API for the artsnob website gives clients reading access to its art-related resources. We used Apiary and specifically the blueprint editor to document the API and create the mock responses from the server. The resources include the four following models: artists, artworks, styles, and collections. These four models have a many-to-many relationship regarding their reference to one another as attributes. Each of the resources may be accessed via the API in the form of a list of all of the instances of that resource, or, given a specific instance id or name, a single instance of the resource. In addition, some resources include ways to retrieve specific subsets of all the instances of a given resource based on the instances that contain certain attributes. Every instance of a resource is conveyed in the form of a JSON object containing attributes.

For the second phase of the project we modified the API more to suit our needs on the front end. Instead of referencing other models in the form of links, models now contain references to the other models in the form of JSON lists that contain name, id pairs. The name will be used for displaying on the screen in order to convey information about the instance to the user. The id is necessary in order to make that name linkable on the page. To connect to the referenced instance, the id can be used to make an API call that returns the appropriate information. This information is then used for the dynamic population of an instance template for that model. In this way, the API provides the most useful abstraction of the database for the front end, providing exactly the information and format that the front end requires.

For the third phase, we wanted to really focus on making the design both pleasing to the eye as well as retaining basic functionality. Pagination was a mystery to us during the second phase, but we were able to handle it in phase three using a smart-table plug in for angular. We also wanted to engage the user with more content in each of the model page templates, so we added tables listing artworks in relevant fields so that the site can really retain its original purpose, engaging a web-surfer in the artwork itself. With such a diverse set of styles as well, some with over 2000 works associated with them, it was our goal to help the user navigate such a dense set of content and data. 

#Resources

##Artists
The artist resource is the largest in terms of attributes and also contains the most ways to access specific subsets of the resource. The primary key of Artists is the unique artist id, which is just a number (this is provided already by the artsy API). The API actions include retrieving all artists, single artists, similar artists to an artist, artists of an artwork, artists having a certain style, and artists of a certain nationality. The API also provides an image of the artist. The artist attributes include links to other artists, artworks made by that artist, style of the artist, and nationality of the artist.

##Artworks
The artwork resource provided by the API consists of all of the works of the artists. These artworks contain attributes about the work such as title, category, medium, date of creation, dimensions, and collecting institution. They also contain a number id to uniquely identify them and an image of the artwork. Artwork instances also contain references to other resources such as the artist who created the work, other similar artworks the style of the work and the nationality of the artist that created the work.

##Styles
Style is a resource that can be used to describe and categorize an artist, an artwork or even a region. Styles contain a unique id as a primary key to distinguish them, a description string that details the background and details of a style, and links to the other resources such as the artists, artworks and nationalities that have this style. There is also an image provided in the object that relates to the style.

##Collection
Collections each have a unique id to differentiate each of them in the API, they will also have the foreign keys needed to get the artworks from each of the collections the artworks belong to. Because a collection can have thousands of artworks we are going to either have to add pagination to display a subset at a time in that collection or to only show off a random subset of artwork that belongs to that collection.

#Style and Layout

As an art website, we knew that creating an aesthetically pleasing UI/UX had to be a priority. We wouldn't want to take away from the experience of beautiful artwork with an ugly UI! We went with a minimalist approach, using a black background and white text. The dark background was designed to put emphasis on the art pieces themselves.
 
The splash page welcomes you into your art browsing experience with the image of a gallery of modern and classic art. We wanted our main page to grab the attention of the viewer and encourage them to explore the website further.

The navigation bar at the top gives helps the user easily transition between pages. It is easy to navigate between models or back to the splash page from any point in the website. The navigation bar also aids in the flow of website by giving the user perspective on where they are.

Artist, Style and Collection model pages all contain tables which list a selection of pieces relevant to each individual instance for the user to browse between. The pieces are listed with their dates and mediums. It was a choice to leave out artist, so that no bias would go into selecting a piece to check out, rather we wanted the viewer to select pieces with interesting titles and media to discover new pieces and artists.

#Search

For our search, we give results based on a textual search of every attribute of every instance of every model. The results come in a form of a linkable instance and the context of where the search phrase was found. These results are separated by which model they are from. The results are also separated into two groups: one as if the query searched for the entire query string and one as if the query was for every word in the query string. These results link back to individual instance pages where the phrase was found.

To generate these results, the backend queries the database for every instance of every model. Each of these results are then examined to see if they contain the query string, and if they do, the relevant information (name of instance, id for linking, and context) are added to the result list. This list is given to the front end in the form of a JSON object available at the /search/<phrase> route. The front end then uses this information to build a page containing these results in a more human readable manner.