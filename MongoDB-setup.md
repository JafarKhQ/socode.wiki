## # This page is simple tutorial how to configure and run database.

1. Download MongoDB from [HERE](https://www.mongodb.org/downloads#production)
2. Download some Mongo management tool. For example [Robomongo](http://robomongo.org/)
3. Extract MongoDB somewhere
4. Run it from cmd using MongoDB\Server\3.0\bin\mongod.exe --noauth
5. Open another cmd window and run MongoDB\Server\3.0\bin\mongo.exe (without d)
6. Type command:  
`use socodeDB`
7. Next type command:  
`db.createUser({user: "socode", pwd: "socode", roles: [ { role: "readWrite", db: "socodeDB" } ] } )`
8. That's it. You can close mongo.exe which is command line for mongoDB. Don't close mongod.exe because this is your database process actually.
9. Connect to the database using Robomongo or different tool to browse/modify data in socodeDB.