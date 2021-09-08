## Servers
- `GET /api/servers/user/:id` - get all user's servers
- `POST /api/servers/create` - create a server
- `PATCH /api/servers/edit/:id` - edit a server name 
- `DELETE /api/servers/:id` - delete a server

## Channels
- `GET /api/channels/server/:id` - get all channels in a server
- `PATCH /api/channels/:id` - edit a channel name
- `POST /api/channels/create/:id` - create a channel in a specific server
- `DELETE /api/channels/:id` - delete a specific channel

## Messages
- `GET /api/messages/channel/:id` - get all messages in a specific channel
- `POST /api/messages/channel/:id/create` - create a message in a specific channel
- `PATCH /api/message/:id` - edit a specific message
- `DELETE /api/message/:id` - delete a specific message