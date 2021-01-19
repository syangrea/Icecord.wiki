# Sample State
```javascript
{
    entities: {
        users: {
            2: {
                id: 2,
                username: "ice1",
                emailAddress: "iccy1"
                 
            },
            10: {
                id: 10,
                username: "ice2",
                emailAddress: "firey1"
            }
        }
        servers: {
            5: {
                id: 5,
                name: "Super Smash",
                link: "https://ssb.com",
                direct_message: false,
                creator_id : 2
            },
            22: {
                id: 22,
                name: "",
                link: "",
                direct_message: true (for direct messaging),
                creator_id: 10
            }
        },
        channels: {
            7: {
                id: 7,
                name: "Tournament Chat",
                serverId: 5,
                creatorId: 2
            },
            100: {
                id: 100,
                name: "Online Chat",
                serverId: 5,
                creatorId: 10
            }
        },
        messages: {
            1: {
                id: 1,
                body: "Haha good game",
                authorId: 2,
                channelId: 100,
                created_at: 2021-01-16 14:47:36.530916, 
                updated_at: 2021-01-17 14:47:36.530916 
            },
            999: {
                id: 999,
                body: "Not today",
                authorId: 10,
                channelId: 100,
                created_at: 2021-01-17 14:47:36.530916, 
                updated_at: 2021-01-18 14:47:36.530916 
            }
        },
        userServers: {
            25: {
                id: 25,
                userID: 5,
                serverId: 5
            },
            88: {
                id: 88,
                userID: 5,
                serverId: 22
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {      (no restriction to create server or channel)
        login: ["Username or password is incorrect"],
        signUp: ["Email or password is invalid"]
    },
    session: { currentUserId: 2}
}
   

```

