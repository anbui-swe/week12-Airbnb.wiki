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

  spotReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    },
  },

  userReviews: {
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