1. how to start, stop, restart and check the service:

sudo systemctl start tomcat
sudo systemctl stop tomcat
sudo systemctl restart tomcat
sudo systemctl status tomcat (this also shows last few logs about service)

2. where each log is and what it contains

HTTP only file all requests errors and POST /opt/tomcat/logs/localhost_access_logs.{DATE}.txt
SERVICE health and what happening into service java errors and so on /opt/tomcat/logs/catalina.out which also generate separate files via {DATE}
Helpful logging commands 
awk '{print $9}' /opt/tomcat/logs/localhost_access_log.*.txt | sort | uniq -c
grep " 404 " /opt/tomcat/logs/localhost_access_log.*.txt
journalctl -u tomcat --since "1 hour ago" -p err

3. the three commands you'd run first when Tomcat is down

sudo systemctl status tomcat
sudo systemctl restart tomcat 
journalctl -u tomcat -n 50

4. the Manager access setup and its security warning

at first we need to understand that the manager access is previleage mode for root, if someone got access to it he can ruin everything 
by deleting webapps and launching hard ones to destroy service, thats why it really secure and by default it not accessible we need to
change config code for getting access to it by adding ip address to it, at first we need to open via sudo <sudo vim /opt/tomcat/conf/tomcat-users.xml>
and create user as admin into manager giving username and passoword for it 

<role rolename="manager-gui"/>
<user username="admin" password="ChangeMe-Str0ng!" roles="manager-gui"/>

after it we need to open IP range from where person who can have access to manager can open it, into 
<sudo vim /opt/tomcat/webapps/manager/META-INF/context.xml>

by adding in line remoteCIDRValve our person Ip address from VM cause it cant open when we use VMs and want to open it into main host
 <allow="127.0.0.0/8,::1/128,192.168.56.0/24" />

