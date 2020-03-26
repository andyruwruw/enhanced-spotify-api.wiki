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
- Contains Full Object
- Contains Simplified Object
- Contains Link Object
- Contains Audio Features
- Contains Audio Analysis
- Get Full Object
- Get Simplified Object
- Get Link Object
- Get Audio Features
- Get Audio Analysis
- Get All Data
- Get Current Data
- Load Full Object
- Load Audio Features
- Load Audio Analysis
- Retrieve Full Object
- Retrieve Audio Features
- Retrieve Audio Analysis
- Play Track
- Get Artists
- Get Album
- Is Liked
- Like
- Unlike
- Get Recommendations
- Add Methods

# Contains Full Object
```
Track.containsFullObject()
```
# Contains Simplified Object
```
Track.containsSimplifiedObject()
```
# Contains Link Object
```
Track.containsLinkObject()
```
# Contains Audio Features
```
Track.containsAudioFeatures()
```
# Contains Audio Analysis
```
Track.containsAudioAnalysis()
```
# Get Full Object
```
Track.getFullObject(enhancedSpotifyAPI)
```
# Get Simplified Object
```
Track.getSimplifiedObject(enhancedSpotifyAPI)
```
# Get Link Object
```
Track.getLinkObject(enhancedSpotifyAPI)
```
# Get Audio Features
```
Track.getAudioFeatures(enhancedSpotifyAPI)
```
# Get Audio Analysis
```
Track.getAudioAnalysis(enhancedSpotifyAPI)
```
# Retrieve Full Object
```
Track.retrieveFullObject(enhancedSpotifyAPI)
```
# Retrieve Audio Features
```
Track.retrieveAudioFeatures(enhancedSpotifyAPI)
```
# Retrieve Audio Analysis
```
Track.retrieveAudioAnalysis(enhancedSpotifyAPI)
```
# Play Track
```
Track.play(enhancedSpotifyAPI, position_ms)
```
# Get Artists
```
Track.getArtists(enhancedSpotifyAPI)
```
# Get Album
```
Track.getAlbum(enhancedSpotifyAPI)
```
# Add Methods
```
Track.containsSimplifiedObject(methods)
```
# Properties



