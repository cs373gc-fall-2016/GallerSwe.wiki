#Artsnob API
The REST API for the artsnob website gives clients reading access to its art-related resources. We used Apiary and specifically the blueprint editor to document the API and create the mock responses from the server. The resources include the four following models: artists, artworks, styles, and nationalities. These four models have a many-to-many relationship regarding their reference to one another as attributes. Each of the resources may be accessed via the API in the form of a list of all of the instances of that resource, or, given a specific instance id or name, a single instance of the resource. In addition, some resources include ways to retrieve specific subsets of all the instances of a given resource based on the instances that contain certain attributes. Every instance of a resource is conveyed in the form of a JSON object containing attributes.

The structure of the documented API lends itself to the ability to distinguish between different subsets of instances of a particular resource. The URL hierarchy structure gives different avenues of access to the resources. For instance, adding /Artist/artwork_id/{id} will yield the artists of a certain artwork specified by the id, while /Artist/style_id/{id} will yield the artists that have a certain style. This pattern allows the access of different categories of the resource based on some resource specification. The resources exposed through this API then can be accessed through links in other instances that just want the instances relating to the resource in question.

#Resources

##Artists
The artist resource is the largest in terms of attributes and also contains the most ways to access specific subsets of the resource. The primary key of Artists is the unique artist id, which is just a number (this is provided already by the artsy API). The API actions include retrieving all artists, single artists, similar artists to an artist, artists of an artwork, artists having a certain style, and artists of a certain nationality. The API also provides an image of the artist. The artist attributes include links to other artists, artworks made by that artist, style of the artist, and nationality of the artist. This resource references every other resource. 

##Artworks
The artwork resource provided by the API consists of all of the works of the artists. These artworks contain attributes about the work such as title, category, medium, date of creation, dimensions, and collecting institution. They also contain a number id to uniquely identify them and an image of the artwork. Artwork instances also contain references to other resources such as the artist who created the work, other similar artworks the style of the work and the nationality of the artist that created the work.

##Styles
Style is a resource that can be used to describe and categorize an artist, an artwork or even a region. Styles contain a unique id as a primary key to distinguish them, a description string that details the background and details of a style, and links to the other resources such as the artists, artworks and nationalities that have this style. There is also an image provided in the object that relates to the style.

##Nationalities
Nationalities are a bit unique from the other resources insofar as they are solely a product of the other three resources. They cannot be found through the Artsy API, and must be created based on the data gathered about the artists and their works and styles. The API abstracts this detail away however and leaves a consistent interface with the other resources. It provides a name, which uniquely identifies it and links to artists, artworks, and styles in common with that nationality. 

#Style and Layout

As an art website, we knew that creating an aesthetically pleasing UI/UX had to be a priority. We wouldn't want to take away from the experience of beautiful artwork with an ugly UI! We went with a minimalistic approach, using a black background and white text. The dark background was designed to put emphasis on the art pieces themselves.
 
The splash page welcomes you into your art browsing experience with the image of a gallery. If you scroll down, there is a small carousel that serves as a "sneak peak" into the rest of the site. We kept the carousel hidden below the primary view in the splash page in order to maintain our minimalistic style. 

The navigation bar at the top gives helps the user easily transition between pages. It is easy to navigate between models or back to the splash page from any point in the website. The navigation bar also aids in the flow of website by giving the user perspective on where they are.
