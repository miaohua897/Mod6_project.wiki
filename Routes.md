# API Routes

## 1. Auth Routes
These routes are for managing the current user:

- **GET** `/api/auth`
  - Description: Authenticates a user
  - Data to Serve: Current user (id, username, email, artist_name)

- **POST** `/api/auth/login`
  - Description: Logs a user in
  - Data to Serve: Current user (id, username, email, artist_name, song_ids, playlist_ids, liked_song_ids, album_ids)

- **GET** `/api/auth/logout`
  - Description: Logs a user out
  - Data to Serve: Status (success or error)

- **POST** `/api/auth/signup`
  - Description: Creates a new user and logs them in
  - Data to Serve: Current user (id, username, email, artist_name)

- **GET** `/api/auth/unauthorized`
  - Description: Returns unauthorized JSON when flask-login authentication fails
  - Data to Serve: Error with message "Unauthorized"

## 2. User Routes
These routes are for managing users:

- **GET** `/api/users`
  - Description: Get all users
  - Data to Serve: List of users (id, username, email, artist_name)

- **GET** `/api/users/:user_id`
  - Description: Get a user by id
  - Data to Serve: User data (id, username, email, artist_name)

## 3. Songs Routes
These routes are for managing songs:

- **GET** `/api/songs`
  - Description: Get all songs
  - Data to Serve: List of songs (id, user_id, title, audio_url, duration, lyrics, genre, release_year, image_url)

- **POST** `/api/songs`
  - Description: Upload a new song
  - Data to Serve: New song data (id, user_id, title, audio_url, duration, lyrics, genre, release_year, image_url)

- **PUT** `/api/songs/:song_id`
  - Description: Update a song (only for logged-in users)
  - Data to Serve: Updated song data (id, user_id, title, audio_url, duration, lyrics, genre, release_year, image_url)

- **DELETE** `/api/songs/:song_id`
  - Description: Delete a song (only for logged-in users)
  - Data to Serve: Status (success or error)

---

## 4. Albums Routes
These routes are for managing albums:

- **GET** `/api/albums`
  - Description: Get all albums
  - Data to Serve: List of albums (id, user_id, title, image_url, release_year, song_ids)

- **POST** `/api/albums`
  - Description: Create a new album (only for logged-in users)
  - Data to Serve: New album data (id, user_id, title, image_url, release_year)

- **PUT** `/api/albums/:album_id`
  - Description: Update an album (only for logged-in users)
  - Data to Serve: Updated album data (id, user_id, title, image_url, release_year, song_ids)

- **DELETE** `/api/albums/:album_id`
  - Description: Delete an album (only for logged-in users)
  - Data to Serve: Status (success or error)

- **POST** `/api/albums/:album_id/songs/:song_id`
  - Description: Add a song to an album (only for logged-in users)
  - Data to Serve: Updated album data (id, user_id, title, image_url, release_year, song_ids)

- **DELETE** `/api/albums/:album_id/songs/:song_id`
  - Description: Remove a song from an album (only for logged-in users)
  - Data to Serve: Updated album data (id, user_id, title, image_url, release_year, song_ids)

---

## 5. Playlists Routes
These routes are for managing playlists:

- **GET** `/api/playlists`
  - Description: Get all playlists of the logged-in user (only for logged-in users)
  - Data to Serve: List of playlists (id, user_id, name, description, image_url, song_ids)

- **POST** `/api/playlists`
  - Description: Create a new playlist (only for logged-in users)
  - Data to Serve: New playlist data (id, user_id, name, description, image_url)

- **PUT** `/api/playlists/:playlist_id`
  - Description: Update a playlist (only for logged-in users)
  - Data to Serve: Updated playlist data (id, user_id, name, description, image_url, song_ids)

- **POST** `/api/playlists/:playlist_id/songs/:song_id`
  - Description: Add a song to a playlist (only for logged-in users)
  - Data to Serve: Updated playlist data (id, user_id, name, description, image_url, song_ids)

- **DELETE** `/api/playlists/:playlist_id/songs/:song_id`
  - Description: Remove a song from a playlist (only for logged-in users)
  - Data to Serve: Status (success or error)

---

## 6. Likes Routes
These routes are for liking/unliking songs:

- [DEPRECATED] **GET** `/api/likes`
  - Description: Get all liked songs of the logged-in user (only for logged-in users)
  - Data to Serve: List of liked songs (song_ids)

- **POST** `/api/likes/:song_id`
  - Description: Like a song (only for logged-in users)
  - Data to Serve: New like data (user_id, song_id)

- **DELETE** `/api/likes/:song_id`
  - Description: Unlike a song (only for logged-in users)
  - Data to Serve: Status (success or error)
