Welcome to my Air-BnB wiki!

# Feature List
*Spots (full CRUD), Reviews (partial CRUD: create, read, and delete)

# FrontEnd
*Redux State State:
# store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}


BackEnd

Database Diagram:
* https://user-images.githubusercontent.com/54010874/185713653-88d604dd-e23f-491a-b74a-54c2970b9dd2.png

ScoreCard: 
*Name: Alex Gonglach
*Project Name: Air-BnB
*Clone: Airbnb
*Feature List: Spots (full CRUD), Reviews (partial CR-D)
*Github: https://github.com/ARGON90/API-Project/
*ScoreCard: https://docs.google.com/spreadsheets/d/1b6fHXlI-zzu686IHRtn_cuaT5oNDW9XPtm-lUKHl25U/edit#gid=1712141062
*DB Schema: https://github.com/ARGON90/API-Project/wiki/
*Live Site: https://argon-api-project.herokuapp.com/