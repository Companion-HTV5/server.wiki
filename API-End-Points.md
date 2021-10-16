Documentation about the API end points which it provides

***

## Create User (COMPLETE)
`POST /api/v1/users`
create a new user and store the user in the database

### body schema:
```
data = {
firstName: "Stewie",
lastName: "Angel",
email: "someemail@mail.com",
password: "12345678",
age: 18,
logs: []
}
```
notes: 
- logs must be empty at first when creating the user
- signup a user
- returns success message or error message in json format
- success message: {success: "User validated"}
- error message: {error: "User not found"}

***

## validate user credentials (COMPLETE)
`POST /api/v1/validate`
check to see if a user exists in the database

### body schema:
```
data = {
email: "Stewie",
password: "12345678"
}
```
notes:
- returns success message or error message in json format
- success message: {success: "User validated", data: &lt;user object&gt;}
- error message: {error: "User not found"}

***

## get all users from database (COMPLETE)
`GET /api/v1/users`
gets a list of all users from the database

notes:
- empty body
- returns a list of json data

***

## check if a user exists (COMPLETE)
`GET /api/v1/users/:user`
gets a user object or an error message

notes:
- :user is an email
- empty body

*** 

## get user's logs (COMPLETE)
`GET /api/v1/:user/logs`
gets all the logs that the user created

notes:
- :user is an email
- empty body

*** 

## patch a log to a user's log array (COMPLETE)
`PATCH /api/v1/:user/logs`

### body schema:
```
data = {
message: "I had an amazing day today!",
mood: "happy"
}

notes:
- :user is an email
- date is already handled during the request
```