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


DAY 2

today i add second tomcat services as a tomcat2 and make these two work as a LoadBalancer with connected proxy.

at first i created the copy of tomcat folder tomcat2 and paste there my all folders with all data into it the main second tomcat making i will add into runbook
sudo mkdir -p /opt/tomcat-node2/{logs,temp,webapps/ROOT,work}
sudo cp -r /opt/tomcat/conf /opt/tomcat-node2/


change ports to 8081 and 8006 into server.xml so the two nodes don't collide.  with using sed command its really useful thing


sudo sed -i 's/port="8005"/port="8006"/; s/port="8080"/port="8081"/' /opt/tomcat-node2/conf/server.xml
grep -n 'port=' /opt/tomcat-node2/conf/server.xml


also made simple page with Name of Node, node.jsp
with this command
echo '<%@ page contentType="text/plain" %>Node 1' | sudo tee /opt/tomcat/webapps/ROOT/node.jsp
echo '<%@ page contentType="text/plain" %>Node 2' | sudo tee /opt/tomcat-node2/webapps/ROOT/node.jsp
sudo chown -R tomcat:tomcat /opt/tomcat-node2 /opt/tomcat/webapps/ROOT

tee command help us to make additions into file, in our case i created text which will into node.jsp with using echo and paste it into node.jsp with using tee 

after it i make tomcat2 service as we did in a previous week, /etc/systemd/system/tomcat2.service
add there all requirements tomcat.service just change two parts description = Apache Tomcat Node 2
and add the new environment CATALINA_BASE(which we create when we have multiple Tomcats) and add tomcat-node2 path

Description=Apache Tomcat Node 2
Environment="CATALINA_BASE=/opt/tomcat-node2"
after it we need to start tomcat2 service and make sure that it works by using curl

sudo systemctl daemon-reload
sudo systemctl enable --now tomcat2
curl http://localhost:8080/node.jsp
curl http://localhost:8081/node.jsp

okay everything works fine, now we need to make changes into apache conf so proxy can share requests evenly

sudo a2enmod proxy_balancer lbmethod_byrequests (enableing module for load balancer)
sudo vim /etc/apache2/sites-available/tomcat.conf

make these changes 
<Proxy "balancer://tomcatcluster">
    BalancerMember http://127.0.0.1:8080
    BalancerMember http://127.0.0.1:8081
    ProxySet lbmethod=byrequests
</Proxy>
ProxyPass / balancer://tomcatcluster/
ProxyPassReverse / balancer://tomcatcluster/


testing that everything works fine 
sudo apachectl configtest && sudo systemctl reload apache2
for i in {1..6}; do curl -s http://localhost/node.jsp; echo; done

The loop makes six requests. You should see Node 1 and Node 2 alternate.
thats all for todays topic


DAY 3

As I understand we have some problems with Load Balancer, when client opens our page and log in into it, the cache about his verification and log in, will automatically send to backend and when he reloads the page he will find that he logged out because Node 2 doesn't know about node1s session

there is Three Fixes 
first is sticky session:
        The Load Balancer allways sends traffic to the same node.
second is Session replication:
        two Instances are synchronized info to each other
third one is external session store:
        which means you have Database or Redis where you past your files or important info like cache and
        Nodes read that database for example to understand what happened there

i Created Session test page with using Claude generated situation

            for d in /opt/tomcat /opt/tomcat-node2; do
            sudo tee $d/webapps/ROOT/session.jsp > /dev/null <<'EOF'
            <%@ page contentType="text/plain" %>
            Node: <%= System.getProperty("catalina.base") %>
            Session: <%= session.getId() %>
            Hits: <%
            Integer n = (Integer) session.getAttribute("n");
            n = (n == null) ? 1 : n + 1;
            session.setAttribute("n", n);
            out.print(n);
            %>
            EOF
            done
            sudo chown -R tomcat:tomcat /opt/tomcat/webapps/ROOT /opt/tomcat-node2/webapps/ROOT

this creates session.jsp file in two nodes and fill with necessary info for future use in Our case we use this code 
            for i in {1..6}; do curl -s -c jar.txt -b jar.txt http://localhost/session.jsp; echo ----; done
To get Outputs, how many times 1 node in 1 session works and unfortunately we get 1 2 1 2 1 2 which is the problem

we will use sticky sessions for fixing this problem
    Adding the jvmRoute= "node1 for second node node2"
    in server.xml files
    sudo sed -i 's/<Engine name="Catalina" defaultHost="localhost">/<Engine name="Catalina" defaultHost="localhost"  
                jvmRoute="node1">/' /opt/tomcat/conf/server.xml
    sudo sed -i 's/<Engine name="Catalina" defaultHost="localhost">/<Engine name="Catalina" defaultHost="localhost"             
                jvmRoute="node2">/' /opt/tomcat-node2/conf/server.xml
    finding matching lines 
    grep -n jvmRoute /opt/tomcat/conf/server.xml /opt/tomcat-node2/conf/server.xml

JVMRoute is NOde identifier that helps us in output for example after every cache we will see the name of node.

make it understandable and readable for APACHE
in tomcat after ports in Proxy part adding  8080 = route=node1 
                                            8081 = route=node2
and adding in the End ProxySet stickysession=JSESSIONID its enabled stickysession and reads IDs and send theData to the same node
and finally we need to check it run this command to check it

sudo apachectl configtest && sudo systemctl reload apache2 (for configuration changes)
rm jar.txt removing last cached Hash
this command shows us how much time works node, and do curl for making test request
for i in {1..6}; do curl -s -c jar.txt -b jar.txt http://localhost/session.jsp; echo ----; done 

but the sticky session has problem when the Node which opens every time the same fired or dumped(idk how to say it correct) , the node2 will make new session with another cache and client will be signed out

we will test new method in a next lessons 

learning program gives me a bonus, that i stuck to its the CATALINA_HOME-s log file showed only APACHE-s IP(last IP which we got) and the fix enable x-forwarded-for into session.xml with RemoteIpValve, but interesting thing that the given code is not fully cause after changes it not works and i find and add requestAttributesEnabled="true" in the secon <Valve> border, it finnaly works 


DAY 4 ------------- HTTPS VIA APACHE


today we create HTTPS connection with self-signed certification (APACHE), at firt i understand the concepts Privat Key, CSR, Certificate, and Self-signed.

then itno /etc/ssl/ create lab directory separate.  create ssl key gen X503, and create CSR for CA signing, and in the end we got crtficate with all necessary things like SAN,Date, Time, Public key part, signing from CA and so on , but it is not enough for browser cause self-signed certificates are not reliable. then we connect it to work with our VM_IP everything which we need to run https, i will add into runbook, we did some changes into tomcat.conf make http to redirect to https permanently, 

i learned the files with suffix bak, they are simple backup for another important file, and i use it with my tomcat.conf file.
then allow firewall 443 port for https, or make sure its not blocked by default, check that everythig works with config tests. then i break it on purpose generate another key connect it in tomcat.conf, and restart the apache2 o i got this kind of error 


            sudo systemctl status apache2
            [sudo] password for twilight:
    × apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: failed (Result: exit-code) since Tue 2026-12-22 12:08:50 UTC; 50s ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 864 ExecStart=/usr/sbin/apachectl start (code=exited, status=1/FAILURE)
        CPU: 65ms

    Dec 22 12:08:50 twilight systemd[1]: Starting apache2.service - The Apache HTTP Server...
    Dec 22 12:08:50 twilight apachectl[887]: AH00558: apache2: Could not reliably determine the server's fully qualified do>
    Dec 22 12:08:50 twilight systemd[1]: apache2.service: Control process exited, code=exited, status=1/FAILURE
    Dec 22 12:08:50 twilight systemd[1]: apache2.service: Failed with result 'exit-code'.
    Dec 22 12:08:50 twilight systemd[1]: Failed to start apache2.service - The Apache HTTP Server.
    lines 1-12/12 (END)
fix it with restoring. its a good point to understand why is it can break.


DAY 5    -------   THE HTTPS FROM TOMCAT

## HTTPS Configuration – Reverse Proxy and Backend

Today, I learned about a second approach to HTTPS configuration.

When a client sends an HTTPS request to our website, the request first reaches the reverse proxy. The proxy performs **TLS termination**, decrypting the incoming encrypted traffic. After decryption, it forwards the request to the backend server.

This approach is suitable for lab environments, but it is not recommended for production environments because the communication between the reverse proxy and the backend server is not encrypted.

To address this, we also configured HTTPS on the backend server, ensuring encrypted communication between the reverse proxy and the backend.

I will document the step-by-step SSL/TLS certificate creation and configuration process in a separate runbook.

and also i delete the password into server.xml and see what happens, i checked the catalina.out file with sudo tail -n 50 /opt/tomcat/logs/catalina.***
and file give full information about what happened and i see the part that it says wrong password.
