# User 

Post /
> Creates a new user

Delete /
> Logs a user out

# Comment

Post /
> Creates a comment

Delete /:id
> Deletes a comment

# Playlists

Post /
> Creates a playlist

Delete /:id
> Deletes a playlist

Post /addsong
> Adds a song to a playlist

Delete /:playlistId/:songId
> Deletes a song from a playlist

# Songs 

Post /upload
> Uploads a song to AWS bucket

Delete /:id
> Deletes a song