`GET /api/v1/users/:_id` search for a particular user from DB using the user _id
***
`POST /api/v1/user` get the id of a user with the `body={email: "emailGoes@here.com"}`
***
`POST /api/v1/users` create a new user when the user sign's up `body={email, password, firstName, lastName, logs: []}`
***
`GET /api/v1/:_id/log` get all user's logs using the user _id
***
`PATCH /api/v1/:_id/logs` add a new log to a user using the user _id 
```
body={
[
{
date: Date, 
message: String, 
mood: String, 
conversations: [
                [
                    {
                        user: String,
                        bot: String
                    }
                ]
               ]
}
]
}
```
***
`GET /api/v1/users` get all users from DB
***
`POST /api/v1/validate/` validate user login credentials `body={email, password}`
***
`GET /api/v1/assemblyai` get assemblyai record voice functionality
***
`PATCH /api/v1/:_id/logs/conversations` save a conversation with the bot and the user