# Storage

https://sde-storage-ws.herokuapp.com/rdb/users:

  `GET /all`  Lists all user in database.

Success Response:

Code: `200 `
Content: 
```json
        [
         {
          "userId":"1",
          "firstname":"Julia",
          "lastname":"Hermann",
          "email":"julia@gmail.com",
          "birthyear":"1993"
         },
         {
          "userId":"10",
          "firstname":"Jacek",
          "lastname":"Rafaelle",
          "email":"Jacek@gmail.com",
          "birthyear":"1993"
         },
         {
          "userId":"11",
          "firstname":"Maurizio",
          "lastname":"Rosanelli",
          "email":"Maurizio@gmail.com",
          "birthyear":"1988"
         },
         {
          "userId":"12",
          "firstname":"Renu",
          "lastname":"Jhalani",
          "email":"Renu@gmail.com",
          "birthyear":"1991"
         }
        ]
```