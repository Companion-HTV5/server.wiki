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
`GET /api/v1/user/validate`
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
- success message: {success: "User validated"}
- error message: {error: "User not found"}

***

## get all users from database (COMPLETE)
`GET /api/v1/users`
gets a list of all users from the database

notes:
- empty body
- returns a list of json data