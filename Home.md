#Internet Music Database (imusicdb.me) Technical Report
Group Name
* iMusicDB

Members
* Carol Ramsey
* Otis Brower
* Christy Tran
* Ruben Elizondo
* Naveen Rajshekhar
* Stewart Johnson

#Introduction

Welcome to the iMusicDB.me website! 

iMusicDB allows you to search your favorite artists, albums and songs, finding just the information you are looking for without all the hassle of the excessive features of iTunes, Spotify and other music databases. You can filter and search for your favorite songs and artists. You can also easily link between artists, albums and songs to find your old favorites and new music too!


#Data Design
The Data Design consists of three main pillars and several lookup tables. The class diagram can be found on yUML, here.

 	for view: http://www.yuml.me/f42abc85

        for edit: http://www.yuml.me/edit/f42abc85 


##Pillar #1 - Artist
###Description
The Artist pillar represents the artist (an individual or a band) who created the music. An individual artist will have separate artist records for each configuration associated with the release of music. For example, Tom Petty has have artist records for Tom Petty, Tom Petty and the Heartbreakers and The Traveling Wilburys. 
###Data Attributes (grid column and link in parenthesis)
* artists ID (N/A, N/A)
* image URL (1, link to Artist detail page)
* artist name (2, link to Artist detail page)
* genre list (3, N/A)
* followers (4)
* popularity (5)

###Relationships
* Each Artist is associated with one or more Albums
* Each Artist is associated with one or more Tracks 

##Pillar #2 - Album
###Description
The Album pillar refers to a release of music by an Artist to the public. Note that this term is different than 'album' in the traditional sense. This definition of Album might be a single, EP, LP, boxed set or any other configuration of releasable, purchasable music. Fields in double dashes are not in the database, but are in the grid.
###Data Attributes
* id (N/A, N/A)
* image URL (1, link to Album detail)
* album name (2, link to Album detail)
* main artist ID (N/A, N/A)
* --main artist name-- (3, link to Artist detail)
* other artists list (4, links to Artist detail)
* type

###Relationships
* Each Album is associated with at least one Track.
* Each Album is associated with one and only one Main Artist. A
* An Album can be associated with zero or more Additional Artists. 

##Pillar #3 - Track
###Description
The Track pillar refers to a single piece of music. Every track is associated with one and only one Album. Even when 'singles' are released to the public, there is an Album in the database to represent the unit of release/purchase that includes a date and price. 
###Data Attributes
* track ID (N/A, N/A)
* tack name (1, link to Track Detail)
* main artist ID (N/A, N/A)
* --main artist name-- (2, link to Artist Detail)
* additional artists ids    (dictionary, artist: ID)
* additional artists names (3, links to Artist Detail)
* track number (3, N/A)
* album ID (N/A, N/A)
* --album name-- (4, link to Album Detail)
* duration (5, N/A)
* explicit (6, N/A)
* popularity (7, N/A)
* preview url (8, N/A)
* direct url (9, N/A)


###Relationships
Each Track is associated with one and only one Album and one or more Artists. The Track Artists are not necessarily the same as the Album Artists for Track's Album. Also, if a single Artist+Track appears on multiple Albums, it will be represented by different Tracks in the database because a Track is specific to an Album and a releasable/purchasable piece of music. 



#Functionality Design 
##Pages
There are three types of pages:
* Home Page - a splash page that provides access to summary pages and about
* Summary Page - one of these for each pillar, a grid of summary data
* Detail Page - one of these for each data item, lists detail, user can follow links between item detail pages
** NOTE - Detail pages will be included in future releases.

##Search
##API Sync

#Technical Components
##Front End (javascript)
##Back End (python)
##Database (Postgres, SQL)
##Web Hosting (Ocean)
##API Data Source (pulling, parsing)


##Search Function

#Components

##RESTfull API

including Obtaining Data

##Hosting
etd. 




