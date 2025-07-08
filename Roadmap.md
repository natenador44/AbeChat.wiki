# Stage 1 - Minimum Viable Product (MVP)
Once the requirements for this stage are met, we will get it set up somewhere so it can be used.

## Requirements
### Functional
- Accounts can be created and stored along with a password hash that can be used for authentication.
- Users can login/authenticate with their account credentials
- Users can send direct messages to other users
- Users can join or be invited to channels or rooms (not sure on the name yet) and send messages to that entire group of people.
- Messages must include the username of the sender and the time it was sent.

### Technical
#### Web UI
Note: The individual "pages" mentioned here don't all have to be separate pages. The actual design of the UI is irrelevant, so long as you are able to _do_ these things from the UI.

- Have a page that allows a user create an account
- Have a page that allows a user to login to their account
- Have a page that allows a user to start a new conversation or join an existing one, whether that be a direct message or a channel/room.
- Have a page that allows a user to type a message, send that message, and view messages sent to them - either from a direct message or a channel/room.
- Will establish a websocket connection with the server so the client can send and receive messages.

#### Service
- Endpoint for creating accounts
- Storing account information (with hashed passwords) in a database
- Endpoint for account authentication (login)
- Endpoint to create a websocket connection for sending and receiving messages from clients
- Handle incoming messages on websocket connections from clients, then parsing and handling those messages properly (e.g. sending a message to another user, or sending a message to many users in a channel/room)
- Handle websocket connection close (e.g. a client closes their web browser or tab)
- Surface an API that can be used to get useful information (e.g. get a list of usernames currently logged in)

## Optional Requirements
- Store message history service side, so clients can search through their messages
- Create a desktop client
- Rich Text Messages
-- Users can write their messages in Markdown, and all messages received are parsed and displayed as Markdown.

***

_**The rest of these stages are subject to change. We might decide to do these in different orders, or create new stages in front of others, stuff like that**_

# Stage 2 - Images
Once these requirements are met, users should be able to upload or access already uploaded images (including GIFS) and attach them to chats as part of the conversation.
 
## Requirements
- Users can upload and/or send images (including GIFs) to the server to be used in chats.

***

# Stage 3 - Security (Encrypted Data)
Once these requirements are met, all messages sent through AbeChatServer can only be read by the user that sent them, or to the users they were sent to (and maybe certain users with elevated privileges). All messages can still be stored server side, but they will be encrypted and the server won't be able to make sense of them. It will just know which users have access to them.
Not sure on the implementation of this one, but it would be a cool feature to have.