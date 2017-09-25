# Setting up solr server

## Debian/Ubuntu solr installation
https://www.howtoforge.com/tutorial/how-to-install-and-configure-solr-on-ubuntu-1404/

port change may not work with ubuntu service command. In that case run solr like this in ubuntu

bin/solr start -p 7983

and stop like this
bin/solr stop -all

##Configuration
 1. Download and run solr server in 7983 port. You will need to change the default port. 
       * Go to bin folder of solar package. Edit solr.in.cmd (windows) or solr.in.sh (linux). Look for SOLR_PORT. If it's commented out (REM), add this line "set SOLR_PORT=7983" (windows) or "SOLR_PORT=7983"(linux). Without quotes of course.
 2. Create the configs for case and act cores. put the configs in solr server. The updated configs can be found in project resources.
 3. Restart solr server
 4. Go to solr admin and check if the cores are available.

 