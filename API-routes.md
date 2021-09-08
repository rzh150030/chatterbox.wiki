## Servers
- `GET /api/servers/user/:id` - get all user's servers
- `GET /api/servers/:id/channels` - get a specific server's channels
- `POST /api/servers/create` - create a server
- `PATCH /api/servers/edit/:id` - edit a server name 
- `DELETE /api/servers/:id` - delete a server

## Channels
- `GET /api/channels/messages` - get all messages in a channel
- `PATCH /api/channels/message/:id` - edit a specific message in the channel
- `POST /api/channels/createMessage` - create a message in the channel