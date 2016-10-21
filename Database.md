# Overview
Below is the the our current design of our database. The models are still flexible and are will require further work.

#Models
There are four main main models in our database, which consists of artists, artwork, style, and geographical region. Artists will have household artist names to artists known within the artwork, ranging from Andy Warhol to Tom Wesselmann. Artwork will include pieces from the artists. Style is the classified style of the artworks. Geographical region is associated to the Artist's nationality. The primary key for each table will be an ID for each instance created by the database. 

##Artist
Artist has the attributes of name, description, birth, death, artwork, style, nationality, and related artists. The description attribute is a short, less than 140 character, description of the artist. Birth and death are the years for those events for the artist. Artwork will be the most famous piece of the artist. The style will be based on what the artist was most widely known for. Nationality will be the region where the artist is from. Related artist will be artists that are similar to the artist based on style.

##Artwork
Artwork will consist the five different attributes name, description, medium, artist, and related pieces. Just as with artist, artwork will have a less than 140 character description of the piece. The medium will be what the artwork is made of, whether it be painting, statue, etc. The artist will be the creator of that artwork. Related pieces will be base on pieces that have similar styles as the one instance of the artwork.

##Style
As said, style is based on the artist. Style has the attribute's of name, description, time period, and related styles, and notable artists. Description will be the same as the prior two models. Time period will be the time the style was most prominent. Related styles will be similar styles that are based from the art genome project from the Artsy API. Notable artists will be the artists that pertain to that style, as given from the artist model.

##Geographical Region
As with style, geographical region is based on the artist's nationality. The features for this model will include location, description, artwork, style, and artist. Location will be synonymous to the name of the geographical region. Description will be a short description of the geographical region's influence. The artwork attribute will be artwork created by artist's from that region. Style will be related to the artist's attribute of style. Artist will be the artist who are born from this region.

#Relationships
Below holds the relationships by each model.

##Artist
One instance for artist will have one artwork, for simplicity. This will hold true for style and geographical region, as well. Each artist will have many artists related to it. This will create a many to many relationship between artist and itself. There will be an association table containing a primary key from the conjunction of the related artists ids with two foreign keys of the individual artist's id.

##Artwork
One instance of artwork will have one artist, medium, and geographical region. Artwork will have a many to many relation with itself for related pieces. There will be an association table containing a primary key from the conjunction of the related artwork ids with two foreign keys of the individual artwork's id.

##Style
One instance of style will have one time period. One style will be related to many artists. Style will have a many to many relationship with itself for related styles. There will be an association table containing a primary key from the conjunction of the related style ids with two foreign keys of the individual style's id.

##Geographic Region
One instance of geographic region will have several artists. This will lead to a one to many relation with the artist model. The artist attribute will be a foreign key of the geographical region. The other attributes will be pulled from the artist model such as piece and style.