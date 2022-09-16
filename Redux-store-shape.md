Redux store shape:
store = {

  session: {},


 spots: {
    [spotId]: {
      spotData,
    },
  },
 
  singleSpot: {
    spotData,
    Images: [imagesData],
    Owner: {
      ownerData,
    },
  },


(spot) reviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
Images: [imagesData],
    },
  },

(user) reviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      Spot: {
        spotData,
      },
      Images: [imagesData],
    },
  },