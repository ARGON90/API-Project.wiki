```
store = {

    session: {
          user {
              id: {unique userId}
              firstName: {user's first name}
              lastName: {user's last name}
              userName: {user's username upon signing up}
              email: {user's email}
                },
               }
     
    spots: {
        id: {unique spot id}
        ownerId: {spot owner's unique id}
        address: {spot's address}
        city: {spot's city}
        state: {spot's state}
        country: {spot's country}
        lat: {spot's latitude}
        lng: {spot's longitude}
        name: {name assigned to spot by owner}
        description: {description assigned to spot by owner}
        price: {price assigned to spot by owner}
        createdAt: {timestamp for spot's creation}
        updatedAt: {timestamp for spot updates}
        avgRating: {average of all spot's ratings, scale of 1-5}
        previewImage: {preview image url designated to spot}
        firstName: {first name of spot owner}
        lastName: {last name of spot owner}
        images: [{
           id: {unique image id}
           imageableid: {image id corresponding to spotId or reviewId}
           url: {url of image}
                 }]
                }

    reviews:{
         Reviews: [{
                {
             id: {unique review id}
             review: {review text designated to a spot by a user}
             stars: {given user's star rating of a spot, scale of 1-5}
             userId: {id of user who created the review}
             spotId: {id of the spot being reviews}
             createdAt: {timestamp for review's creation}
             updatedAt: {timestamp for review updates}
                    }
          User: {
            id: {id of user creating the review}
            firstName: {first name of user creating review}
            lastName: {last name of user creating review}
                 }
          Spot: {
             id: {id of spot being reviewed}
             ownerId: {id of owner of spot being reviewed}
             address: {spot's address}
             city: {spot's city}
             state: {spot's state}
             country: {spot's country}
             lat: {spot's latitude}
             lng: {spot's longitude}
             name: {name assigned to spot by owner}
             description: {description assigned to spot by owner}
             price: {price assigned to spot by owner}
                 }
          Images: [{
                id: {unique id of image}
                imageableId: {id corresponding to spotId or reviewId}
                url: {url of the image}
                  }]
                 }]
       
```