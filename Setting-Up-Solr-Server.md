## Downloading Solr
1. Go to [this link](http://lucene.apache.org/solr/downloads.html) to download the solr.zip file of your desired version. We downloaded [solr-5.5.4](http://archive.apache.org/dist/lucene/solr/5.5.4/) from archive.
2. Unzip the zipped folder in your local machine.

## Running Solr
1. Open command prompt from it's bin folder. In our case it was 'D:\LawBase\solr-5.5.4\solr-5.5.4\bin'
2. Run the following command to start the solr.
````
solr start 
````
It'll start the solr at default port no 8983.
To start solr in some other port, run the following command with your desired port no-
````
solr start -p 7983
````
3. You can check if the solr has started correctly from your browser. Just go to "localhost:[port no]". In our case, it was at "localhost:7983". It loads a Solr Admin page.
4. To stop the solr, type the following command in the command prompt:
````
solr stop -p 7983
````
To stop all the solr running in your PC, run the following command:
````
solr stop -all
````

## Solr Core Installation
1. Create the config for 'act' & 'case'. You can find the updated case & act core in your project's resource folder. In our case it was in 'lawbase/resource' folder.
2. Copy the act & case folder from there to your solr server's 'server/solr' folder. In our case we copied it to 'D:\LawBase\solr-5.5.4\solr-5.5.4\server\solr' folder.
3. Restart the solr server.
4. To check if the core has been installed correctly: Go to the solr admin page in your browser "localhost:[portNo]". Click on 'Core Admin' from the sidebar. You'll see the name of your cores-case & act-in there. 

## Changing Core
Each time core is changed you need to restart the solr server & rebuild the index. Please check the file 'Solr Case Search' to find out how to rebuild the index.
