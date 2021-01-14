# Frontend Routes

* `/`
    * `Landing`
* `/login`
    * `LoginForm`
* `/signup`
    * `SignupForm`
* `/server` (should never be accessed as is. should be accessed along with the following routes)
    * `ServerList`
        * `ServerListItem`
    * `CurrentUserBar` (little box on all routes that show icon, name, speaker, headphone, setting icons)
* `/server/home/:serverId` (after logged in, where app lands)
    * `Chatbox` (essentially message list)
        * `Header`
        * `Message`
        * `MessageBox` (where to input new messages)
* `/server/:serverId/channels/:channelId`
    * `ChannelList`
        * `ChannelListItem`
    * `Chatbox` (essentially message list)
        * `Header`
        * `Message`
        * `MessageBox` (where to input new messages)
    * `UserList`
        * `UserListItem`

Notes: Form to create channel and server are just modal forms. Will not need route for it.

