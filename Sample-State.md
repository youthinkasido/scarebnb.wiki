```{
    entities: {
        spots: {
            1: {
                id: 1, 
                name: 'Island Paradise',
                description: 'A peaceful condo. Walking distance from the beach',
                max_guests: 5,
                room_type: 'Private',
                address: '3735 Spinnaker Resorts',
                country: 'US',
                state: 'South Carolina', 
                city: 'Hilton Head'
                neighborhood: 'map',
                bedrooms: 2,
                bathrooms: 2,
                rating: 10,
                amenities: ['gym', 'pool', 'spa' ,'beach', 'billiards']
                images: ['front.jpg','back.jpg','side.jpg']
                reviews_id: [1,4,22,19,76
            },

            users: {
                id: 1
                first_name: 'Lenny',
                last_name:  'D'Shwartz',
                email: 'theshwartzenator@gmail.com',
                booking_ids: [193,35,16]
            },
            reviews: {
                id: 1
                review_by_user: 'Sporkus Blump',
                comment: 'I broke the couch',
                rating: 3
            },
             bookings: {
                id: 1,
                spot_id: 8,
                booker_id: 84,
                start_date: '10/05/19',
                end_date: '10/10/19',
                price_per_day: 105,
                guests: 4
            },
                
            ui: {
                loading: true/false
            },
                
            errors: {
                login: ["Incorrect username/password combination"]
      
            },
            session: { currentUserId: 25 }
            }
        }
    }
}```
