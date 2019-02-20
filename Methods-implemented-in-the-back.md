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

## Answers :

- POST to api/answers, with a body containing { user, answer, field } where answer is the chosen answer and field the field of the answered question.

Update the user given the chosen answer. Returns the new user.

## Questions : 

- POST to api/questions, with an user as a body.

Returns { question, isFinish, user } where isFinish is a boolean (true if there is no more question to ask yet, false otherwise), question is the new question to ask (is not isFinish) ans user the user updated.