AnBnB is a clone of Airbnb where users can shop around for a spot to enjoy their vacations, or becoming a host and providing a home for their customers to relax. 
Link to test out website : https://anbnb.herokuapp.com/

## Tech Stack
Frameworks, Libraries, and Platform:

* JavaScript 
* React 
* Redux 
* Express.js
* HTML5 
* CSS3 
* NodeJS

Database:

* SQLite

Hosting:

* Heroku

## How to run Locally

1. Clone/download the repo

2. Open two terminals, in one cd into the backend and the other cd into the frontend

3. In the backend run npm install and run npm start

4. In the frontend run npm install and run npm start


### Environment Info:
* PORT=8000
* DB_FILE=db/dev.db
* JWT_SECRET=«generate_strong_secret_here» 
* JWT_EXPIRES_IN=604800


###  Database Setup:
1.  npx dotenv sequelize db:migrate
1.  npx dotenv sequelize db:seed:all


### Features To Add:
Bookings Feature and Edit a review


### Challenges
* My biggest challenge on the backend was getting the setting up the api routes and all the CRUDs.
* My biggest challenge on the front end was understanding how to manipulate the response from the backend and organizing the components in a logical setting to create a sense of intuitiveness



### Things To Improve

* Optimize code throughout project
* Add more features to resemble airbnb
