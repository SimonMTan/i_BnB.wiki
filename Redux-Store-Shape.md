```
store = {
  session: {
    user:{}
   },

  allSpots:{
    allSpots:{
     [spotId]: {
       spotData,
     }
    }
  },

  singleSpot: {
    spotData,
    SpotImages: [imagesData],
    Owner: {
      ownerData,
    },
  },

  spotReviews:{
   spotReviews:{
    [reviewId]: {
      reviewData,
     User: {
        userData,
     },
     ReviewImages: [imagesData],
    }
   }
  }
  ```