**Dump the whole database**:

`mongodump --port 27017 --username "root user" --password "password of root user" --authenticationDatabase "admin" `

**Dump indidual database:**

`mongodump --port 27017 --username "root user" --password "password of root user" --authenticationDatabase "admin" --db lawbase`



"dump" folder can be found at /usr/bin/

**mongorestore:**
mongo restore will restore the whole dump into database.

`mongorestore --port 27017 --username "root user" --password "password of root user"  --authenticationDatabase "admin" --db marketing /opt/backup/mongodump-2011-10-24`

`mongodump --port 27017 --username "username" --password "hidden" --authenticationDatabase "admin" --db lawbase --out=/opt/backup/mongodump-2019-12-04`

**mongoimport:**
mongo import will restore the partial collection in destined database.

`mongoimport --port 27017 --username "root user" --password "password of root user"  --authenticationDatabase "admin" --db marketing --file /usr/bin/dump/lawbase`