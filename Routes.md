# API Routes

## 2. Songs Routes
These routes are for managing songs:

- **GET** `/api/songs`
  - Description: Get all songs (for browsing)
  - Data to Serve: List of songs (id, title, audioUrl, duration, genre)

- **POST** `/api/songs`
  - Description: Upload a new song
  - Data to Serve: New song data (id, title, audioUrl, duration, genre, userId)

- **PUT** `/api/songs/:id`
  - Description: Update a song (only for logged-in user)
  - Data to Serve: Updated song data (id, title, audioUrl, duration, genre)

- **DELETE** `/api/songs/:id`
  - Description: Delete a song (only for logged-in user)
  - Data to Serve: Status (success or error)

---

## 3. Albums Routes
These routes are for managing albums:

- **GET** `/api/albums`
  - Description: Get all albums (for browsing)
  - Data to Serve: List of albums (id, title, coverImageUrl, userId)

- **POST** `/api/albums`
  - Description: Create a new album
  - Data to Serve: New album data (id, title, coverImageUrl, userId)

- **DELETE** `/api/albums/:id`
  - Description: Delete an album (only for logged-in user)
  - Data to Serve: Status (success or error)

- **PUT** `/api/albums/:id`
  - Description: Update an album (only for logged-in user)
  - Data to Serve: Status (success or error)

- **POST** `/api/albums/:id/songs`
  - Description: Add a song to an album
  - Data to Serve: Updated album data (id, songIds)

- **DELETE** `/api/albums/:id/songs`
  - Description: Remove a song from an album
  - Data to Serve: Updated album data (id, songIds)

---

## 4. Playlists Routes
These routes are for managing playlists:

- **GET** `/api/playlists`
  - Description: Get all playlists of the logged-in user
  - Data to Serve: List of playlists (id, user_id, name, description, image_url, songs)

- **POST** `/api/playlists`
  - Description: Create a new playlist
  - Data to Serve: New playlist data (id, user_id, name, description, image_url)

- **GET** `/api/playlists/:id`
  - Description: Get a playlist (only for logged-in user)
  - Data to Serve: Playlist data (id, user_id, name, description, image_url, songs)

- **POST** `/api/playlists/:id/songs/:song_id`
  - Description: Add a song to a playlist
  - Data to Serve: Updated playlist data (id, user_id, name, description, image_url, songs)

- **DELETE** `/api/playlists/:id/songs/:song_id`
  - Description: Remove a song from a playlist
  - Data to Serve: Updated playlist data (id, user_id, name, description, image_url, songs)

---

## 5. Likes Routes
These routes are for liking/unliking songs:

- **GET** `/api/likes`
  - Description: Get all liked songs of the logged-in user
  - Data to Serve: List of liked songs (songIds)

- **POST** `/api/likes`
  - Description: Like a song
  - Data to Serve: New like data (userId, songId)

- **DELETE** `/api/likes`
  - Description: Unlike a song
  - Data to Serve: Status (success or error)
