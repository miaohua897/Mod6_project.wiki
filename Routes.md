# API Routes

## 1. Songs Routes
These routes are for managing songs:

- **GET** `/api/songs`
  - Description: Get all songs
  - Data to Serve: List of songs (id, user_id, title, audio_url, duration, lyrics, genre, release_year, image_url)

- **POST** `/api/songs`
  - Description: Upload a new song
  - Data to Serve: New song data (id, user_id, title, audio_url, duration, lyrics, genre, release_year, image_url)

- **PUT** `/api/songs/:id`
  - Description: Update a song (only for logged-in users)
  - Data to Serve: Updated song data (id, user_id, title, audio_url, duration, lyrics, genre, release_year, image_url)

- **DELETE** `/api/songs/:id`
  - Description: Delete a song (only for logged-in users)
  - Data to Serve: Status (success or error)

---

## 2. Albums Routes
These routes are for managing albums:

- **GET** `/api/albums`
  - Description: Get all albums
  - Data to Serve: List of albums (id, user_id, title, image_url, release_year, song_ids)

- **POST** `/api/albums`
  - Description: Create a new album (only for logged-in users)
  - Data to Serve: New album data (id, user_id, title, image_url, release_year)

- **PUT** `/api/albums/:id`
  - Description: Update an album (only for logged-in users)
  - Data to Serve: Updated album data (id, user_id, title, image_url, release_year, song_ids)

- **DELETE** `/api/albums/:id`
  - Description: Delete an album (only for logged-in users)
  - Data to Serve: Status (success or error)

- **POST** `/api/albums/:id/songs`
  - Description: Add a song to an album (only for logged-in users)
  - Data to Serve: Updated album data (id, user_id, title, image_url, release_year, song_ids)

- **DELETE** `/api/albums/:id/songs`
  - Description: Remove a song from an album (only for logged-in users)
  - Data to Serve: Updated album data (id, user_id, title, image_url, release_year, song_ids)

---

## 3. Playlists Routes
These routes are for managing playlists:

- **GET** `/api/playlists`
  - Description: Get all playlists of the logged-in user (only for logged-in users)
  - Data to Serve: List of playlists (id, user_id, name, description, image_url, song_ids)

- **POST** `/api/playlists`
  - Description: Create a new playlist (only for logged-in users)
  - Data to Serve: New playlist data (id, user_id, name, description, image_url)

- **PUT** `/api/playlists/:id`
  - Description: Update a playlist (only for logged-in users)
  - Data to Serve: Updated playlist data (id, user_id, name, description, image_url, song_ids)

- **POST** `/api/playlists/:id/songs/:song_id`
  - Description: Add a song to a playlist (only for logged-in users)
  - Data to Serve: Updated playlist data (id, user_id, name, description, image_url, song_ids)

- **DELETE** `/api/playlists/:id/songs/:song_id`
  - Description: Remove a song from a playlist (only for logged-in users)
  - Data to Serve: Status (success or error)

---

## 4. Likes Routes
These routes are for liking/unliking songs:

- **GET** `/api/likes`
  - Description: Get all liked songs of the logged-in user (only for logged-in users)
  - Data to Serve: List of liked songs (song_ids)

- **POST** `/api/likes`
  - Description: Like a song (only for logged-in users)
  - Data to Serve: New like data (user_id, song_id)

- **DELETE** `/api/likes`
  - Description: Unlike a song (only for logged-in users)
  - Data to Serve: Status (success or error)
