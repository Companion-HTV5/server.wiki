Welcome to the server wiki!

`POST /api/v1/users`
create a new user and store the user in the database

body schema

```
data = {
firstName: "Stewie",
lastName: "Angel",
email: "someemail@mail.com",
age: 18,
logs: []
}
```
logs must be empty at first when creating the user