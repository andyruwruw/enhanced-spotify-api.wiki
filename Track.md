# Usage
First load in either the entire package or just the track object.
```
let EnhancedSpotifyAPI = require('enhanced-spotify-api');
let Track = EnhancedSpotifyAPI.Track();
```
or 
```
let { Track } = require('enhanced-spotify-api');
```

When creating a new instance of a Track, you'll need to pass in a Spotify Track ID.
```
let trackID = "";
let myTrack = new Track(trackID);
```
or 
```
let track = {
   id: ""
};
let myTrack = new Track(track);
```



