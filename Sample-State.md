{
    entities: {
        users: {
            1: {
                id: 1,
                email: "richyrich@gmail.com",
            },

            2: {
                id: 2,
                email: "travisscott@gmail.com",
            }
        },

        listings: {
            1: {
                id: 1,
                listing: "20 Room Mansion",
                listing: "20 Room Mansion",
                listing: "20 Room Mansion",
                listing: "20 Room Mansion",
            }
        },

        channels: {
            1: {
                id: 1,
                name: "#2020-12-28-cohort",
                ownerId: 1,
                private: false,
                dm: false 
            }
        },

        channelSubscriptions: {
            1: {
                id: 1,
                subscriberId: 1,
                channelId: 1
            }
        },

        privateChannelInvitations: {
            1: {
                id: 1,
                invitee_id: 1,
                channel_id: 2
            }
        },

        dmSessions: {
            1: {
                name: "1.2",
                user1Id: 1,
                user2Id: 2
            }
        },

        messages: {
            1: {
                body: "Cool channel!",
                messageableId: 1,
                messageableType: "channel"
            },

            2: {
                body: "Hi!",
                messageableId: 1,
                messageableType: "dm"
            }
        }
    },

    ui: {
        loading: false,
        modal: false
    },

    errors: {
        login: ["Incorrect credentials"],
    },

    session: {
        currentUserId: 1
    }
}