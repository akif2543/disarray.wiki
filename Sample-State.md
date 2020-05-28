```js
 {
  entities: {
     users: {
      1: {
        id: 1,
        username: "gordian_knot",
        avatar: "url",
        serverAlias: {
          20: "thunkmaster",
          25: "lemonWedge",
          30: "Alex Lee",
        },
        conversationIds: [345, 973],
        mutualFriendIds: [2],
        mentionIds: [97842, 1349, 3454],
      },
       2: {
        id: 2,
        username: "jskim",
        avatar: "url",
        serverAlias: {
          20: "json me",
          25: "kimkona",
          30: "json kim",
        },
        conversationIds: [456, 796],
        mutualFriendIds: [1],
        mentionIds: [97142, 245],
      },
       3: {
        id: 3,
        username: "mulva",
        avatar: "url",
        serverAlias: {
          20: "utaurent",
          25: "mularky",
          30: "lalo",
        },
        conversationIds: [234, 976],
        mutualFriendIds: [1, 2],
        mentionIds: [1236, 9283],
      },
     },
     servers: {
       20: {
         id: 20,
         name: "The Lair",
         image: "url",
         channelIds: [123, 546, 9835],
         memberIds: [2, 3, 56, 757, 90],
         ownerId: 1,
       },
       25: {
         id: 25,
         name: "Aviato",
         image: "url",
         channelIds: [12, 65, 09, 86, 45],
         memberIds: [10, 1, 23, 4, 3],
         ownerId: 2,
       },
       30: {
         id: 30,
         name: "App Academy TAs",
         image: "url",
         channelIds: [128, 2374, 73432, 81231],
         memberIds: [1, 2, 3, 4, 5, 6, 7, 8,],
         ownerId: 3,
       },
     },
     channels: {
       262: {
         id: 262,
         name: "general",
         serverId: 20,
         messageIds: [9809, 8717, 8763, 7816497, 918231],
         pinIds: [234, 897, 2375],
       },
       317: {
         id: 317,
         name: "memes",
         serverId: 20,
         messageIds: [123, 453, 567, 5867, 245],
         pinIds: [123],
       },
       498: {
         id: 498,
         name: "Rails",
         serverId: 30,
         messageIds: [87, 862, 8635, 6745, 324],
         pinIds: [],
       },
     },
     conversations: {
       604: {
         id: 604,
         memberIds: [1, 2, 3],
         messageIds: [123, 345, 657],
         pinIds: [],
       },
       616: {
         id: 616,
         memberIds: [1, 2, 3],
         messageIds: [987, 65, 423],
         pinIds: [234, 897, 2375],
       },
       786: {
         id: 786,
         memberIds: [1, 2, 3],
         messageIds: [1231, 987, 86, 897, 8698],
         pinIds: [234, 776],
       },
     },
     messages: {
       808: {
         id: 808,
         body: "ok squad, cometh the hour",
         authorId: 1,
         mentionedIds: [2, 3, 5, 6],
         channel: true/false,
         channelId: 786
       },
       898: {
         id: 898,
         body: "anyone have a sec to help debug?",
         authorId: 3,
         mentionedIds: [1, 3],
         channel: true/false,
         channelId: 262,
       },
       900: {
         id: 900,
         body: "I too know things",
         authorId: 2,
         mentionedIds: [],
         channel: true/false,
         channelId: 498,
       },
     },
  },
  ui: {
    loading: true/false,
    modalOpen: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    message: ["Message failed to send"],
  },
  session: { currentUserId: 55 }
}
```
