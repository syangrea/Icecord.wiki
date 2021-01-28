# MVP List

Icecord, a Discord clone, is a chat application that allows users to create or join a server that others can join, chat, and build a community.

## 1. Hosting on Heroku (01/19/2021)

## 2. Account creation, login, and guest/demo login (01/20/2021, 2 days)
* Users can create an account, log in and logout
* Users can sign in as a guest to demo the application
* Logged out user can only access the root page, log in, sign up forms

## 3. Servers (01/22/2021, 2 days)
* Logged in users can create servers
* Logged in users can join servers
* Servers can have any number of users
* Within a server, users can see a list of all users in that server
* Each server has a thumbnail as the button to click to get into the server
* Has a link that is unique to each server. Can send link to others so they can join.
* Creator can edit server name, or delete a server


## 4. Channels within servers (01/26/2021, 2 days) 
* Logged in users that are in a specified server can create channels within the server
* A server can have any number of channels but will always begin with a "general" server
* Within a server, users can see a list of all channels in that server
* Can go into a channel to start chatting
* Creator can edit or delete a channel

## 5. Live Chat (01/27/2021, 2 days)
* Users can live chat, meaning one user in the chat can send a message and without refreshing, others in that chat can see the new message
* Logged in users can chat with others in a channel
* Messages sent within the current date shows time sent
* Messages sent before the current date shows date sent.
* Should have a line divider for each day
* Can scroll up to see old messages
* Messages will show sender's name and profile picture 
* message sender can edit or delete a message

## 6. Direct Messaging via private servers (01/29/2021, 1 days)
* Logged in users can privately chat with other users
* All user's names and icons (ex. In  user list in servers) can be right clicked that shows a dropdown which has a message option
* Whenever you try to message someone by clicking the message button on right click, whether or not a message was ever sent, a private server is created
* Whenever someone messages you, a private server is created
* There is a "home" page that has a list of anyone you have ever opened a private server with
* A private server doesn't have channels
* A private server is just a channel that on creation, adds both users (without have to pass a link) to the server

## 7. Production README (01/29/2021 0.5 days)

Notes:
* There is a discover server page where users can just click on one and preview a server with a join server button at the top of the page
* Should do this after to allow demoing to be easier