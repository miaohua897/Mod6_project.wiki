# State Shape

## Session
```json
{
    "session": {
        "user": {
            "id": 1,
            "username": "Mehwish",
            "email": "mehwish@example.com",
             "artist_name":  "mehwish hanif",
            "songIds": [101, 102],        // Songs uploaded by the user
            "albumIds": [201],       // Albums created by the user
            "playlistIds": [301, 302], // Playlists created by the user
            "likedSongIds": [101]    // Songs liked by the user
        }
    }
}

{
    "songs": {
        "101": {
            "id": 101,
            "title": "Song A",
            "audio_url": "/songs/songA.mp3",
            "duration": 210,
            "genre": "Pop",
            "image_url": "/albums/albumX.jpg",
            "release_year": 2020,
            "lyrics": "sample lyrics",
            "user_id": 1
        },
        "102": {
            "id": 102,
            "title": "Song B",
            "audio_url": "/songs/songB.mp3",
            "duration": 180,
            "genre": "Rock",
            "image_url": "/albums/albumX.jpg",
            "release_year": 2020,
            "lyrics": "sample lyrics",
            "user_id": 1
        },
        "103": {
            "id": 103,
            "title": "Song C",
            "audio_url": "/songs/songC.mp3",
            "duration": 200,
            "genre": "Jazz",
            "image_url": "/albums/albumX.jpg",
            "release_year": 2020,
            "lyrics": "sample lyrics",
            "user_id": 3
        }
    }
}

{
    "albums": {
        "201": {
            "id": 201,
            "title": "Album X",
            "image_url": "/albums/albumX.jpg",
            "release_year": 2020,
            "user_id": 1,
            "songIds": [101, 102]
        },
        "202": {
            "id": 202,
            "title": "Album Y",
            "image_url": "/albums/albumY.jpg",
            "release_year": 2020,
            "user_id": 2,
            "songIds": [103]
        }
    }
}

{
    "playlists": {
        "301": {
            "id": 301,
            "name": "My Favorite Songs",
            "description": "some description",
            "image_url": "https://dummyurl",
            "user_id": 1,
            "song_ids": [101]
        },
        "302": {
            "id": 302,
            "name": "Rock Collection",
            "description": "some description",
            "image_url": "https://dummyurl",
            "user_id": 1,
            "song_ids": [102]
        }
    }
}


  