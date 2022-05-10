# Auth/Users
## Users can sign up, log in, or log in as demo user.
* GET /signup
* POST /signup
* GET /login
* POST /login

# Comments
## Users can create, view, edit, and delete comments
* GET /api/users/:userId/comments
Get all user's comments
* POST /api/videos/:videoId/comments
Create comment
* PUT /api/videos/:videoId/comments/:commentId
Edit/update comment
* DELETE /api/videos/:videoId/comments/:commentId
Remove comment


# Playlists
## Users can create, view, edit, and delete playlist
* GET /api/users/:userId/playlists
Get all user's playlists
* POST /api/users/:userId/playlists
Create playlist
* PUT /api/users/:userId/playlists/:playlistId
Edit/update playlist
* DELETE /api/users/:userId/playlists/:playlistId
Remove playlist

# Videos
## Users can create, watch, edit, and delete videos
* GET /api/videos
Get all videos
* GET /api/videos/:videoId
Get a single video and info
* POST /api/videos
Create video
* PUT /api/videos/:videoId
Edit video's title, description, thumbnail
* DELETE /api/videos/:videoId
Delete video
