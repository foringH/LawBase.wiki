# Authentication Setup
# Installation
# Config File 
In mongod.conf file,
1. Set your log file path under systemLog.
2. Set your database path in dbPath.
3. Set the security authorization as "enabled".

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
