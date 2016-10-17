#Internet Music Database (imusicdb.me) Technical Report
Group Name
* iMusicDB

Members
* Carol Ramsey
* Otis
* Christy Tran
* Ruben
* Naveen 

#Introduction

Welcome to the iMusicDB.me website! 

iMusicDB allows you to search your favorite artists, albums and songs, finding just the information you are looking for without all the hassle of the excessive features of iTunes, Spotify and other music databases. You can filter and search for your favorite songs and artists. You can also easily link between artists, albums and songs to find your old favorites and new music too!


#Design

##Pillars
###Artist
The Artist pillar represents the artist (an individual or a band) who created the music. An individual artist will have separate artist records for each configuration associated with the release of music. For example, Tom Petty has have artist records for Tom Petty, Tom Petty and the Heartbreakers and The Traveling Wilburys. 

###Album
The Album pillar refers to a release of music by an Artist to the public. Note that this term is different than 'album' in the traditional sense. This definition of album might be a single, EP, LP, boxed set or any other configuration of releasable, purchasable music. An Album must contain at least one song. An Album is associated with one or many Artists. 

###Track
The Track pillar refers to a single piece of music. Every track is associated with one and only one Album. Even when 'singles' are released to the public, there is an Album in the database to represent the unit of release/purchase that includes a date and price.  

###Songs
all songs belong to an album

##Relationships
Each Artist is associated with zero or more albums. Artists is associated with zero or more tracks. Note that an Artist can be associated with a single Track and not associated with the Album 


##Data Issues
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




