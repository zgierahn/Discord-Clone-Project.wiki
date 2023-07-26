Welcome to the Discord-clone wiki!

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
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData,
        },
        Venue: {
          venueData,
        },
      },
    },
    // In this slice we have much more info about the event than in the allEvents slice.
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      // Note that venue here will have more information than venue did in the all events slice.
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
    },
  },
};
