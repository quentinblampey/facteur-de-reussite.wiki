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

PUT to api/users/:id, with a body of type user : {}

Returns the old version of the user.


## Questions : 

- GET to api/questions : {}

Get all the questions

- GET to api/questions/ : {idQ: idQ}

Get the question that follows a specified answer and the corresponding answers to that question.