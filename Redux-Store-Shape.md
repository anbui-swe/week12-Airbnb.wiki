Redux store shape:


session: {


user: {
id,
 firstName,
 lastName,
 username,
 email
},


  spots: {
id,
ownerId
name,
address,
city,
state,
country,
lat,
lng,
name,
description,
price,
avgRating,
previewImage
},


  reviews: {
id,
userId,
spotId,
images,
review,
stars
},


}