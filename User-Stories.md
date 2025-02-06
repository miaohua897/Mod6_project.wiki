## 🎶 Songs

### 🔍 Viewing Songs
**As a registered or unregistered user, I want to be able to view all songs available on the platform.**

**When I visit the homepage:**
- I would like to see a list of all available songs with their cover image, title, and artist name.
- As a registered user, I want to see my library of songs in a sidebar aligned to the left side of the page.
- The sidebar will include the cover image and title for each song in my library.
- As an unregistered user, I want to see a prompt for adding songs in a sidebar aligned to the left side of the page.
- I would like to be able to click on a song to view its details.

**When I visit the details page of a song:**
- I would like to be able to see the song's cover image, title, artist name, release year, duration, and lyrics near the top of the page.
- I would like to be able to see the song's title, artist, like button (if I am a registered user), and duration in a table below its lyrics.
- I would like to be able to play the song from its details page.

### 📤 Uploading Songs
**As a registered user, I want to be able to upload songs to the platform.**

**When I visit the homepage:**
- I would like to see a sidebar aligned to the left side of the page that allows me to click a button to upload a song.
- When I click this button, a modal will open.

**When I open the upload song modal:**
- I would like to be able to upload an audio file, enter a title, enter a duration, enter lyrics, enter a release year, select a genre, enter a cover image URL, and upload an audio file for my song.
- Upon submission, I would like the song to appear in the list of all available songs, and I would like to be redirected to the song's details page.

**When I enter invalid data while uploading my song:**
- I would like the website to inform me of any validation errors (e.g., missing title, unsupported file type).
- I would like my entries to remain populated in the form so I don't have to re-enter them.

### ✏️ Editing Songs
**As a registered user, I want to be able to edit my uploaded songs.**

**When I visit the details page of one of my uploaded songs:**
- I would like to see a menu button that opens a dropdown menu with an option to edit my song.
- When I click the option to edit my song, a modal will open.
- I would like to be able to edit the song's title, duration, lyrics, release year, genre, cover image, and/or audio file.
- Upon submission, I would like my changes to immediately reflect in the list of all available songs and in the song's details page, and I would like to be redirected to the song's details page.

**When I enter invalid data while editing my song:**
- I would like the website to inform me of any validation errors (e.g., unsupported file type).
- I would like my entries to remain populated in the form so I don't have to re-enter them.

### ❌ Deleting Songs
**As a registered user, I want to be able to delete my uploaded songs.**  

**When I visit the details page of one of my uploaded songs:**
- I would like to see a menu button in the song's table row that opens a dropdown menu with an option to delete my song.
- When I click the option to delete my song, a modal will open.
- I would like the website to ask for confirmation before I delete my song.
- Once deleted, I expect the song to be removed from my list and from the platform.

## 🎼 Albums

### 🔍 Viewing Albums
**As a registered or unregistered user, I want to be able to view all albums available on the platform.**  

**When I visit the homepage:**
- I would like to see a list of all available albums with their cover image, title, and artist.
- As a registered user, I want to see my library of albums in a sidebar aligned to the left side of the page.
- The sidebar will include the cover image and title for each album in my library.
- As an unregistered user, I want to see a prompt for adding albums in a sidebar aligned to the left side of the page.
- I would like to be able to click on an album to view its details.

**When I visit the details page of an album:**
- I would like to be able to see the album's cover image, title, artist name, release year, number of songs, duration, and song list.
- I would like to be able to see the title, artist, like button (if I am a registered user), and duration of each song in the album as a row in a table below the album's details.
- I would like to be able to play any song in an album from the album's details page.

### 📤 Adding Albums
**As a registered user, I want to be able to add albums to the platform.**

**When I visit the homepage:**
- I would like to see a sidebar aligned to the left side of the page that allows me to click a button to add an album.
- When I click this button, a modal will open.

**When I open the add album modal:**
- I would like to be able to enter a title, cover image URL, and release year for my album.
- Upon submission, I would like the album to appear in the list of all available albums, and I would like to be redirected to the album's details page.

**When I enter invalid data while creating my album:**
- I would like the website to inform me of any validation errors (e.g., missing title, unsupported file type).
- I would like my entries to remain populated in the form so I don't have to re-enter them.

### ✏️ Editing Albums
**As a registered user, I want to be able to edit my albums.**

**When I visit the details page of one of my albums:**
- I would like to see a menu button below my album's cover image that opens a dropdown menu with an option to edit my album.
- When I click the option to edit my album, a modal will open.
- I would like to be able to edit the album's title, cover image, and release year.
- Upon submission, I would like my changes to immediately reflect in the list of all available albums and in the album's details page, and I would like to be redirected to the album's details page.

**When I enter invalid data while editing my album:**
- I would like the website to inform me of any validation errors (e.g., unsupported file type).
- I would like my entries to remain populated in the form so I don't have to re-enter them.

### ➕ Adding Songs to an Album
**As a registered user, I want to be able to add songs to an album I created.**

**When I visit the details page of one of my albums:**
- Under the last song in my album, I would like to see a dropdown menu that contains a list of all my uploaded songs that are not already in my album.
- When I select a song in this list, that song is added to my album.
- After adding a song, I expect the album to update in real-time.

### ❌ Removing Songs From an Album
**As a registered user, I want to be able to remove songs from my albums.**

**When I visit the details page of one of my albums:**
- I would like to see a menu button next to each song in my album that opens a dropdown menu with an option to delete my song.
- When I delete my song, the song should no longer be part of the album but should still exist in my uploaded songs list.

### 🗑️ Deleting Albums
**As a registered user, I want to be able to delete my albums.**

**When I visit the details page of one of my albums:**
- I would like to see a menu button below my album's cover image that opens a dropdown menu with an option to delete my album.
- When I click the option to delete my album, a modal will open.
- The system should ask for confirmation before deletion.
- I would like the website to ask for confirmation before I delete my album.
- Once deleted, I expect the album to be removed from my list and from the platform.

## ❤️ Likes

### 👍 Liking a Song
**As a registered user, I want to be able to like songs.**  

**When I visit the details page of a song or an album:**
- I would like to see a like button in between a song's artist name and duration in the table listing the song/album's songs.
- The like button should be colored to reflect that the song(s) has/have not been liked.
- When I click the like button of a song I have not liked, it should change color instantly to reflect that I liked the song.

### 👎 Unliking a Song
**As a registered user, I want to be able to unlike songs I have previously liked.**  

**When I visit the details page of a song I have liked or an album with songs I have liked:**
- I would like to see a like button in between a song's artist name and duration in the table listing the song/album's songs.
- The like button should be colored to reflect that the song(s) has/have been liked.
- When I click the like button of a song I have liked, it should change color instantly to reflect that I unliked the song.

## 📂 Playlists

### 🔍 Viewing Playlists
**As a registered user, I want to be able to see all of my playlists.**

**When I visit the homepage:**
- As a registered user, I want to see my library of playlists in a sidebar aligned to the left side of the page.
- The sidebar will include the cover image and title for each playlist in my library.
- The first playlist I see will always be "Liked songs"
- I would like to be able to click on a playlist to view its details.
- As an unregistered user, I want to see a prompt for creating playlists in a sidebar aligned to the left side of the page.
- I would like to be able to click on a playlist to view its details.

**When I visit the details page of a playlist:**
- I would like to be able to see the playlist's cover image, title, owner username, number of songs, and duration near the top of the page.
- I would like to be able to see the title, artist, album, like button (if I am a registered user), and duration of each song in the playlist as a row in a table below the playlist's details.
- I would like to be able to play any song in a playlist from the playlist's details page.

### 📤 Adding Playlists
**As a registered user, I want to be able to add playlists to the platform.**

**When I visit the homepage:**
- I would like to see a sidebar aligned to the left side of the page that allows me to click a button to create a playlist.
- When I click this button, a modal will open.

**When I open the create playlist modal:**
- I would like to be able to enter a title, description, and cover image URL for my playlist.
- Upon submission, I would like the playlist to appear in my list of playlists, and I would like to be redirected to the playlist's details page.

**When I enter invalid data while creating my playlist:**
- I would like the website to inform me of any validation errors (e.g., missing title, unsupported file type).
- I would like my entries to remain populated in the form so I don't have to re-enter them.

### ✏️ Editing Playlists
**As a registered user, I want to be able to edit my playlists.**

**When I visit the details page of one of my playlists:**
- I would like to see a menu button below my playlist's cover image that opens a dropdown menu with an option to edit my playlist.
- When I click the option to edit my playlist, a modal will open.
- I would like to be able to edit the playlist's title, description, and cover image URL.
- Upon submission, I would like my changes to immediately reflect in my list of playlists and in the playlist's details page, and I would like to be redirected to the playlist's details page.

**When I enter invalid data while editing my playlist:**
- I would like the website to inform me of any validation errors (e.g., unsupported file type).
- I would like my entries to remain populated in the form so I don't have to re-enter them.

### ➕ Adding a Song to a Playlist
**As a registered user, I want to be able to add songs to my playlists.**  

**When I visit the details page of a song or album:**
- I would like to see a menu button in the song's table row that opens a dropdown menu with an option to add the song to one of my playlists.
- When I click the option to add the song to one of my playlists, a modal will open.
- Once a song is added, my playlist should update in real-time.

**When I open the add to playlist modal:**
- I would like to see a dropdown menu that contains a list of all of my playlists that do not include this song.
- Upon submission, I would like the song to immediately appear in the playlist I selected.

### ❌ Removing a Song From a Playlist
**As a registered and logged-in user, I want to be able to remove songs from my playlists.**  

**When I visit the details page of one of my playlists:**
- I would like to see a menu button in each song's table row that opens a dropdown menu with an option to remove the song from my playlist.
- When I remove a song, the song should no longer be part of my playlist but should still exist in the list of all available songs.