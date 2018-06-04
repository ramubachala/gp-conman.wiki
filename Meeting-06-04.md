A content management website…

User:

Could be a regular user, who wants to upload media and share the media with his favorites, or other users.

User should be able to login. Signup. Usermanagement.

Landing page: Past history of what he shared. His favorites. Upload button. Timeline of what files were shared with him. Logout button. Notifications showing what has been shared.
Other tabs: View media uploaded (separate page). Account management (separate page). 

APIs:

User management:

Api/login/register: (username, password, first name, last name, email) – success or failure.
Api/login/signin: (username, password) – token 
Api/login/signout: (token)
Api/login/profileupdate: (token, username, firstname, lastname, email)
Api/login/password_reset: (email) – redirect to login screen

Landing page:
Api/landing/timeline: (Most recently uploaded from favorites)
Api/landing/way to consume files that were uploaded by favorites: (alerts showing the file details)
Api/Notifications: (live websocket, event processor on the server, look up favorites for user and send notifications to all live websockets.)
Api/follow/Add: (add a favorite)
Api/follow/lookup: (email) – favorite id, email
Api/follow/unfollow: (favoriteid)
Api/follow/list: (current user id) – gets a list of fav ids back
Api/media/upload: (current token, media file details, needs discussion)
Api/media/show: (user id..token) – get a list of media files, with thumbnails, date uploaded, size, reshareds)
Api/account management/Invite other users:
Api/account management/Quota increase:


https://Draw.io 
Azure Cosmos DB
Azure blob storage

Bin list:

Sharing links
Permissions on text files uploaded
Re-share with his favorites

