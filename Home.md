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
The Data Design consists of three main pillars and several lookup tables.

##Pillar #1 - Artist
###Description
The Artist pillar represents the artist (an individual or a band) who created the music. An individual artist will have separate artist records for each configuration associated with the release of music. For example, Tom Petty has have artist records for Tom Petty, Tom Petty and the Heartbreakers and The Traveling Wilburys. 
###Data Attributes
* artists ID
* artist name
* followers
* genres (list)
* image url
* popularity

###Relationships
* Each Artist is associated with zero or more Albums
* Each Artist is associated with zero or more Tracks. 

##Pillar #2 - Album
###Description
The Album pillar refers to a release of music by an Artist to the public. Note that this term is different than 'album' in the traditional sense. This definition of Album might be a single, EP, LP, boxed set or any other configuration of releasable, purchasable music. Da
###Data Attributes
* all artists (dictionary; artist: ID)
* ID
* image url
* direct url
* main artist
* main artist ID
* name
* type

###Relationships
* Each Album is associated with at least one Track.
* Each Album is associated with one and only one Main Artist. A
* An Album can be associated with zero or more Additional Artists. 

##Pillar #3 - Track
###Description
The Track pillar refers to a single piece of music. Every track is associated with one and only one Album. Even when 'singles' are released to the public, there is an Album in the database to represent the unit of release/purchase that includes a date and price. 
###Data Attributes
* artists (dictionary, artist: ID)
* main artist ID
* direct url
* duration
* explicit
* name
* popularity
* preview url
* track ID
* track number

###Relationships
Each Track is associated with one and only one Album and one or more Artists. The Track Artists are not necessarily the same as the Album Artists for Track's Album. Also, if a single Artist+Track appears on multiple Albums, it will be represented by different Tracks in the database because a Track is specific to an Album and a releasable/purchasable piece of music. 

##Lookup Tables
The following lookup tables will be accessed by the application.
* Genre
* Record Label


##Data Issues PROBABLY DELETE
??????? Idea of a Main Artist?
what if a single recording/song is on multiple albums
what if prince doesn't really have a name
what about the Chain Smokers?

#Functionality Design 
##Pages
There is a Home Page and one page for each of the three pillars of data. The Home page will have a splash screen and provide access to the pillar pages via a menu and also featurettes on the Home Page. Each of the three pillar pages will have a table of data with scrolling and pagination. Note that there are no detail pages for each Artist, Album or Track. From one pillar screen, the user can click on data items in a record/row to get to 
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




