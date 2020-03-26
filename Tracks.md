The **Tracks** object is built to **retrieve track data in as few requests** as possible as well as **analyze a set of tracks**.

# Documentation
- Usage
- Methods
- Properties

# Usage
## Importing the Tracks Class
First load in either the entire package or just the track object.
```
let EnhancedSpotifyAPI = require('enhanced-spotify-api');
let Tracks = EnhancedSpotifyAPI.Tracks();
```
or 
```
let { Tracks } = require('enhanced-spotify-api');
```

## Creating a New **Tracks** Instance

When creating a new instance of a Tracks, you can either choose to initialize it or leave it empty.

Initializing with an array of tracks (Track instances, data objects or strings): 
```
let tracks = ["3HKpZgez8S4TS2F0sWLvAR", "3mVvHX2unymAji6lBRuzBg", "4SDywo3ykB2PEthjXvo1UP"];
let myTracks = new Tracks(tracks);
```
or
```
let tracks = [{ id: "3HKpZgez8S4TS2F0sWLvAR" }, { id: "3mVvHX2unymAji6lBRuzBg" }, { id: "4SDywo3ykB2PEthjXvo1UP" }];
let myTracks = new Tracks(tracks);
```
or
```
let track1 = new Track("3HKpZgez8S4TS2F0sWLvAR");
let track2 = new Track("3mVvHX2unymAji6lBRuzBg");
let track3 = new Track("4SDywo3ykB2PEthjXvo1UP");
let tracks = [track1, track2, track3];
let myTracks = new Tracks(tracks);
```
Initializing with one track (Track instance, data object or string):
```
let track = new Track("3HKpZgez8S4TS2F0sWLvAR");
let myTracks = new Tracks(track);
```
or 
```
let trackID = "3HKpZgez8S4TS2F0sWLvAR";
let myTracks = new Tracks(trackID);
```
or 
```
let track = { id: "3HKpZgez8S4TS2F0sWLvAR" };
let myTrack = new Tracks(track);
```
Initializing as empty:
```
let myTrack = new Tracks();
```

# Methods
- Add Track
- Remove Track
- Concatenate Tracks
- Get Full Objects
- Get Simplified Objects
- Get Link Objects
- Get Audio Features
- Get Audio Analysis
- Get All Data
- Get Current Data
- Retrieve Full Objects
- Retrieve Audio Features
- Retrieve Audio Analysis
- Audio Feature Averages
- Audio Feature Distributions
- Is Liked
- Like All
- Unlike All
- Get Artists
- Get Albums
- Create Playlist
- Play All

# Properties



