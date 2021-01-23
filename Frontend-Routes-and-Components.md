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
    * `Modal` (to edit server name, owner)
        * `ModalScreen`
        * `EditServerForm`
    
* `/server/home/:serverId` (after logged in, where app lands)
    * `DirectConversationsList` (lists all private servers/direct messages user has
        * `DirectConversationsListItem`
    * `Chatbox` (essentially message list)
        * `Header`
        * `Message`
        * `MessageBox` (where to input new messages)
* `/server/:serverId
    * `UserList`
        * `UserListItem`
        * `UserPopup` (to initiate DM convo)
    * `ChannelList`
        * `ChannelListItem`
    * `Modal` (to edit channel name)
        * `ModalScreen`
        * `EditChannelForm`
* `/server/:serverId/channels/:channelId`
    
    * `Chatbox` (essentially message list)
        * `Header`
        * `Message`
        * `MessageBox` (where to input new messages)
  
    
* `/server/discover` (can discover new servers to join)
    * `CommunityList`
        * `CommunityListItem`

Notes: 
* Form to create channel and server are just modal forms. Will not need route for it.
* Discover page will just have one or two demo servers to choose from


