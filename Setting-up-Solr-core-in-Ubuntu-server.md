Solr resides on /var/solr folder.
We need to copy the resources from the project directory to /var/solr/data directory.
To copy act use this command

`cp -a /root/lawbase/resources/act /var/solr/data`

So that act folder will be copied into data folder. Same things goes for case too.

After that we need to add core from the solr web app. Hit [serverip:8983]
then follow these steps:
1. click Add Core
2. name : act
3. instanceDir: act
4. dataDir: data
5. config: conf/solrconfig.xml
6. schema: conf/schema.xml 
7. Add Core

After that restart solr. Go to the application and rebuildIndex.
Finally restart the application. Now we are ready to go.