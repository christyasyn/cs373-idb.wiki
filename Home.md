#Internet Music Database (imusicdb.me) Technical Report
Group Name
* iMusicDB

Members
* Carol Ramsey
* Otis Brower
* Christy Tran
* Ruben Elizondo
* Naveen Rajshekhar

#Introduction

Welcome to the iMusicDB.me website! 

iMusicDB allows you to search your favorite artists, albums and songs, finding just the information you are looking for without all the hassle of the excessive features of iTunes, Spotify and other music databases. You can filter and search for your favorite songs and artists. You can also easily link between artists, albums and songs to find your old favorites and new music too!


#Design

##Pillars
###Artist
The Artist pillar represents the artist (an individual or a band) who created the music. An individual artist will have separate artist records for each configuration associated with the release of music. For example, Tom Petty has have artist records for Tom Petty, Tom Petty and the Heartbreakers and The Traveling Wilburys. Data items for Artist include: 
* name
* albums (array)
* genre (array) 
* followers count
* image URL
* ID


###Album
The Album pillar refers to a release of music by an Artist to the public. Note that this term is different than 'album' in the traditional sense. This definition of Album might be a single, EP, LP, boxed set or any other configuration of releasable, purchasable music. Data items for Album include:
* name
* tracks (array)
* artists (array)
* record label
* release date
* popularity
* image URL
* ID

###Track
The Track pillar refers to a single piece of music. Every track is associated with one and only one Album. Even when 'singles' are released to the public, there is an Album in the database to represent the unit of release/purchase that includes a date and price. Data items for Track include:
* name
* artists (array)
* duration
* track number
* preview URL
* popularity
* ID


##Relationships
Each Artist is associated with zero or more Albums and zero or more Tracks. Each Album is associated with at least one Track and one and only one Main Artist. An Album can be associated with zero or more Additional Artists. Each Track is associated with one and only one Album and one or more Artists. The Track Artists are not necessarily the same as the Album Artists for Track's Album. Also, if a single Artist+Track appears on multiple Albums, it will be represented by different Tracks in the database because a Track is specific to an Album and a releasable/purchasable piece of music. 

??????? Idea of a Main Artist?


##Data Issues PROBABLY DELETE
what if a single recording/song is on multiple albums
what if prince doesn't really have a name
what about the Chain Smokers?

##Platforms

##Search Function

#Components

##RESTfull API

including Obtaining Data

##Hosting
etd. 




