## Accessible methods from the front : 

- Creation of a user : 

GET to api/users/initget, with body : {pseudo: "pseudo"}
Checks the database, if the user already exists, creates its profile.
In all cases, returns an instance of user.

- GET to api/questions : {}

Get all the questions

- GET to api/questions/ : {idQ: idQ}

Get the question that follows a specified answer and the corresponding answers to that question.