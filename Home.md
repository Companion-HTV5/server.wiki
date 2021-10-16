Welcome to the server wiki!

`POST /api/v1/users`
create a new user and store the user in the database

body schema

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
logs must be empty at first when creating the user