# Documentation
- Usage
- Methods
- Properties

# Usage
## Importing the Artist Class
First load in either the entire package or just the Artist class.
```
let EnhancedSpotifyAPI = require('enhanced-spotify-api');
let Artist = EnhancedSpotifyAPI.Artist();
```
or 
```
let { Artist } = require('enhanced-spotify-api');
```

## Creating a New **Artist** Instance

When creating a new instance of a Artist, you'll need to pass in a Spotify Artist ID.
```
let artistID= "3IYUhFvPQItj6xySrBmZkd";
let myArtist = new Artist(artistID);
```
or 
```
let artist = { id: "3IYUhFvPQItj6xySrBmZkd" };
let myArtist = new Artist(artistID);
```

# Methods
