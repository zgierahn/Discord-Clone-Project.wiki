Welcome to the Discord-clone wiki!
```.js

store = {
  session: {},
  servers: {
    allServers: {
      [serverId]: {
        serverData,
      },
      optionalOrderedList: [],
    },
    singleServer: {
      serverData,
      channel: {
        messages: {
         messageData,
         reactions: {
           reactionData
        },
      },
    },
  },
  channels: {
    allChannels: {
      [channelId]: {
        channelData,
      },
    },
    singleChannel: {
      channelData
    },
  },
  messages: {
   allMessages: {
     [messageId]: {
       messageData
       },
   singleMessage: {
     messageData
     },
   },
   },
  reactions: {
   reactionData
   },  
};
```