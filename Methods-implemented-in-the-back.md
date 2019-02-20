# Accessible methods from the front : 

## Users :

- Creation of a user : 

POST to api/users/initget, with body : {pseudo: "pseudo"}

Checks the database, if the user already exists, creates its profile.
In all cases, returns an instance of user.

- Getting all users : 

GET to api/users

Returns the list of users

- Getting a single user by his ID:

GET to api/users/:id

Returns the user 

- Updating an user with his ID : 

PUT to api/users/:id, with an user as a body.

Returns the old version of the user.

## Answers :

- POST to api/answers, with a body containing { user, answer, field } where answer is the chosen answer and field the field of the answered question.

Update the user given the chosen answer. Returns the new user.

## Questions : 

- GET to api/questions : {}

Get all the questions

- POST to api/questions, with an user as a body.

Get { question, isFinish, user } where isFinish is a boolean (True if there is no more question to ask yet, False otherwise), question is the new question to ask (is not isFinish) ans user the user updated.