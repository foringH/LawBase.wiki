# Installation
Follow the instructions of [this](https://www.youtube.com/watch?v=FwMwO8pXfq0) video.  

# Create user in admin Database
open mongo client. 

`show dbs`
`use admin`
````
db.createUser(
  {
    user: "rootTest",
    pwd: "test",
    roles: [ { role: "root", db: "admin" } ]
  }
)
````

Make sure that in the application.properties file following lines have been added.

````
spring.data.mongodb.database=lawbase
spring.data.mongodb.authentication-database=admin
spring.data.mongodb.username=rootTest
spring.data.mongodb.password=test
````

Now run the project.

## You can ignore rest of the instructions.

# Config File 
If there is no config file, you need to create a file named 'mongod.conf' first.
In mongod.conf file, write the following & save the file.
````
systemLog:
   destination: file
   path: "C:/data/mongod.log"
   logAppend: true
   verbosity: 1

storage:
   dbPath: "C:/data/db"

security:
   authorization: "enabled"
````
1. Set your log file path under systemLog.
2. Set your database path in dbPath.
3. Set the security authorization as "enabled".
4. Move the mongod.conf file to your mongoDB/bin folder. In my case I had to add it to 'C:\Program Files\MongoDB\Server\3.4\bin' folder.

# Starting the Mongo Database
Open Command Prompt & type the following to run the mongo database with the above configuration from the bin folder.
````
mongod -f mongod.conf
````

# Authentication Setup
1. Run the roboMongo. In the shell, type the following to create an user to access the database.
````
db.createUser(
  {
    user: "rootTest",
    pwd: "test",
    roles: [ { role: "root", db: "admin" } ]
  }
)
````
2. In the gradle project application.properties file, set the authentication details for the mongodb connection. Type everything without space & do not press 'enter' at the end of the file.
````
spring.data.mongodb.database=lawbase
spring.data.mongodb.authentication-database=admin
spring.data.mongodb.username=rootTest
spring.data.mongodb.password=test
````

# Installation
