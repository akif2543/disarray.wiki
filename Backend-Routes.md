# Backend Routes

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

- `GET /api/users` - returns user info for search
- `GET /api/users/:id` - returns user profile info
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit user profile
- `DELETE /api/users/:id` - delete if current user

### `user_relationships`

- `GET /api/relationships` - get friends/blocks of current user
- `GET /api/users/:user_id/friends` - get mutual friends for a user
- `POST /api/relationships` - befriend/block a user
- `DELETE /api/relationships/:relationship_id` - unfriend/unblock a user

### `session`

- `POST /api/session` - sign in
- `DELETE /api/session` - sign out

### `servers`

- `GET /api/servers` - returns server info for explore/search
- `POST /api/servers` - create a new server. Also automatically makes the creator a member of that server.
- `PATCH /api/servers/:id` - edit server info

### `channels`

- `GET /api/servers/:server_id/channels` - get all channels for a specific server
- `POST /api/channels` - create a new channel
- `PATCH /api/channels/:id` - create a new channel
- `DELETE /api/channels/:id` - delete a channel

### `conversations`

- `GET /api/users/:user_id/conversations` - get all conversations for a specific user
- `POST /api/conversations` - create a new direct message conversation

### `memberships`

- `GET /api/servers/:server_id/members` - get all members for a specific server
- `GET /api/users/:user_id/servers` - get mutual servers for a user or all servers for current user
- `GET /api/conversations/:conversation_id/members` - get all members for a specific conversation
- `POST /api/memberships` - create a new server/conversation membership
- `PATCH /api/memberships/:id` - change server alias
- `DELETE /api/memberships/:id` - remove a server/conversation membership

### `messages`

- `GET /api/channels/:channel_id/messages` - get limited recent messages for a channel
- `GET /api/conversations/:conversation_id/messages` - get limited recent messages for a conversation
- `POST /api/messages` - create new message
- `PATCH /api/messages/:message_id` - edit message
- `DELETE /api/messages/:message_id` - delete message

### `pins`

- `POST /api/pins` - pin message to a channel
- `DELETE /api/pins/:id` - unpin message from channel

### `mentions`

- `GET /api/mentions` - get the current user's mentioned messages
