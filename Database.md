# Overview
Below is the the our current design of our database. Though it is beyond what is expected of us for this project, we believe this database will provide the best user experience of for our users. 
![](http://yuml.me/ec4bbbc1)
#Models
There are four main models in our database, which consists of artists, artwork, style, and the Collecting institution the artwork belongs to. Artists will have household artist names to artists known within the artwork, ranging from Andy Warhol to Pablo Picasso. Artwork will include pieces from the artists. Style is the classified style of the artworks. Collection is associated to each artwork and will show what region they are being stored in. Collections can range from local users on our API website to the National Museum of Art.

##Artist
Artist has the attributes of name, birthday, hometown, gender, and a list of artworks they have made. Every Artist has a story and we plan on telling that with the name and basic background attributed of each artist. To keep it simple we chose to display the name, birthday and gender. The hometown is also displayed to show that every artist has a beginning and a starting place just like a grade school child who could be browsing the website. Followed by a list of their artwork that has the information required to give a clear understanding of each individual piece. 

##Artwork
Artwork will consist the seven different attributes; title, category, medium, artist, collection, style and date. Just as with artist, each artwork tells a different story while it is being created it is given a date that it is finished, a title and each piece of art also has an artist. While creating the artwork each piece of art has a category that it can be placed in, a medium that describes how the art was made and a style that describes how the art looks and feels. Finally, as the art is finished and shown off to the world many artworks have found themselves into a collection.

##Style
As said, style is based on the artworks. Style has the attribute's of name, description, artworks of that style the number of artworks and the number of artists that have worked with this particular style. Description will be a good chunk of text that will describe the style. Some styles are time periods and others are the actual classification of what flavor of artwork it belongs to like classical or figurative. The description will help make all of this clear. The number of artworks that belong to this style to give a quick overview of how common or popular a particular style may be. The number of artists that have worked with a particular style to also help portray how common or popular a style may be. with these two numbers you can see if many artists only created a few works of this style or if few artists create many works of this style. Lastly there will be a link to the artworks of that style so its easy to explore the style to the fullest.

##Collection
The Collection will tell the end story of each artwork describing where it has come to reside. Each collection has a name such as the British Museum used in a previous example in the introduction. Collections also have a type to convey if they are institutions or private collection or a museum. If the name does not convey where a collection exists we have a region field to show the general location of a collection. If someone was particularly interested with a collection we also have a link to their website so any information we cannot offer can be found on there. Lastly, each collection will have a list of artwork that resides there so its easy to navigate through all the works at a particular Collecting institution.

#Relationships
Below holds the relationships by each model.
![](http://yuml.me/f0b76bb6)
##Artist
Each artist will have many artworks related to it. This will create a many to many relationship between artist and itself. There will be an association table containing a primary key from the conjunction of the artwork that the artist with that unique artist ID has created.

##Artwork
One instance of artwork will have one artist and collection related to it. Artwork will have a many to many relation with style for the number of different types of styles that one artwork can be. There will be an association table containing a primary key from the conjunction of the related artwork ids with two foreign keys of the individual artwork's id.

##Style
Each Style has a many to many relationship to artwork because every artwork will have one to many styles and each style can have one to many artworks. There will be an association table containing a primary key from the conjunction of the Style of the artwork with that unique artwork ID.


##Collection
Each Collection will have one to many artworks. There will be an association table containing a primary key from the conjunction of the artwork that the Collection with that unique artwork ID belongs to.

# Data Scraping
The [Artsy API](https://developers.artsy.net/) is the primary data source for Artsnob. Artsy's RESTful web service provides information about thousands of artists, artworks, and art collectors as JSON objects. Once our models and their relationships were implemented with SQLAlchemy all that was needed to build the database was a Python script using the Requests library. It was simple to iterate over all data exposed by the API thanks to its paginated responses.