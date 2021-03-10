# Sample State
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
                adress: "10 Hill Rd",
                city: "Los Angeles",
                country: "United States",
                zipCode: 90210,
                price: 3,500,
                description: "private 20 room mansion with housekeeping and private chef",
            }
            2: {
                id: 2,
                listing: "2 Room Duplex",
                adress: "20 Beatles Rd",
                city: "Beverley Hills",
                country: "United States",
                zipCode: 90210,
                price: 1,500,
                description: "2 Bedroom duplex in prime Beverley Hills",
            }
        },

        Reservations: {
            1: {
                id: 1,
                listingId: 2,
                begDate: 03/21/21,
                endDate: 03/26/21,
                numOfGuests: 2,
            }
        },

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