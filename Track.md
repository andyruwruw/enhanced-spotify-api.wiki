# Documentation
- Usage
- Methods
- Properties

# Usage
## Importing the Track Class
First load in either the entire package or just the track object.
```
let EnhancedSpotifyAPI = require('enhanced-spotify-api');
let Track = EnhancedSpotifyAPI.Track();
```
or 
```
let { Track } = require('enhanced-spotify-api');
```

## Creating a New **Track** Instance

When creating a new instance of a Track, you'll need to pass in a Spotify Track ID.
```
let trackID = "3HKpZgez8S4TS2F0sWLvAR";
let myTrack = new Track(trackID);
```
or 
```
let track = { id: "3HKpZgez8S4TS2F0sWLvAR" };
let myTrack = new Track(track);
```

# Methods

# Properties



