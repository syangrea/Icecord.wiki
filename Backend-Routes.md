# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns a specific users data, and all the servers they are in
* `POST /api/users` - signs up a new user
### `session`
* `POST /api/session` - login user
* `DELETE /api/session` - logout user
### `servers`
* `GET /api/servers/:id` - returns a specific server, and all the channels inside it
* `POST /api/servers` - create a new server
### `channels`
* `GET /api/channels/:id` - returns a specific channel and all the messages in that channel
* `POST /api/channels` - create a new channel
### `messages`
* `POST /api/messages` - create a new message
### `userServers`
* `POST /api/userServers` - user joins a server
* `DELETE /api/userServers` - user leaves a server

Notes: Messages don't need a `GET` because when a specific channel is `GET`, it will also return all the messages of that channel.
