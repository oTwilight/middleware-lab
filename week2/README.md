Day 1:
I started with checking status codes i learned about them but i am messy with them cause i usually don't remember them 
i know that the 1** status code appears when client wants to connect to server and between them going HANDSHAKE 
2** -s are success codes which means everything okay i am opening the page
3** -s means that the main url is changed and Redirect to the correct one 
4** -s are client side errors
5** 0s are server sides errors

also i read about x-forwarded-for, which help to find client IP address which can get lost into network layer because in real 
world applications you have many proxys and load balancers and the Log file looks only what give you the last service,app,proxy
and the client real IP address lost into many layers of networking, thats why we need x forwarded for which carries the client IP when http works

today i learned that 403 its when everything is okay but something for purpose dont give access to server appears like Forbidden
404 link is no find
503 is backend problem service unreachable (today i ran apache and tomcat and in one short moment i disabled tomcat which is our backend but the apache server is UP and work and i got 503 status code)


I installed Apache2 create for it proxy which will work with my tomcat, set up tomcat configs for apache, and open in a WEB, i see that 
there is one interesting thing when i check tomcats access log from CATALINA_HOME i see that there is only one IP address shows and its mine
but when i checked the apache tomcat access logs which i configured , it show me whole logs from CATALINA_HOME and reverse proxy, there i see 
only local host ip address and yeah thats wonderfull

oke now the main part Building...


we need to install apache2 i use this code it gives me Claude
<sudo apt update && sudo apt install -y apache2>
configuring that the apache is currently runing
sudo systemctl status apache2 Note: if not need just run it by sudo systemctl start apache2

in my ubuntu host proxy modules are enabled by default but i recommend you to make sure its enabled or not with this command

sudo a2enmod proxy proxy_http it will show you output such as proxy enabled


part from documentation:
we need create site config file, with this command for connecting apache2 proxy to tomcat
sudo nano /etc/apache2/sites-available/tomcat.conf
and paste here this config which gives us
<VirtualHost *:80>
    ServerName lab.local
    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/
    ErrorLog ${APACHE_LOG_DIR}/tomcat_error.log
    CustomLog ${APACHE_LOG_DIR}/tomcat_access.log combined
</VirtualHost>
VirtualHost *:80: this site answers on port 80.
ProxyPreserveHost On: passes the original host name to Tomcat.
ProxyPass: forwards incoming requests to Tomcat.
ProxyPassReverse: rewrites redirect headers coming back from Tomcat, so clients don't see port 8080.
ErrorLog / CustomLog: Apache's own logs, which are separate from Tomcat's.

${APACHE_LOG_DIR} = /var/log/apache2/

so we now create everything for proxy and it works well now we need to update links that the apache2 to look to our tomcat not bydefault apache page, check syntax errors and run application without 8080

sudo a2dissite 000-default $Note: which is in etc/apache2/site-available/000-default.conf
sudo a2ensite tomcat Note: enable the conf which we want
sudo apachectl configtest: Note: check for sintax errors
and reload for new config files sudo systemctl reload apache2

