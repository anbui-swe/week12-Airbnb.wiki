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

reviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },

      Images: [imagesData],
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