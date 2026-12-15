DAY 1

i created the VM with ubuntu 24.04, install there tomcat and java  with using this command. 
"sudo apt update && sudo apt install -y openjdk-17-jdk wget java -version"

after installation i created dedicated user cause in reals servers we need to do it 
"sudo useradd -m -U -d /opt/tomcat -s /bin/false tomcat" 
-m its about creating home folder for tomcat
-U creates group with the same name tomcat
-d sets home to /opt/tomcat 
/bin/false nobody can login to tomcat

after this we change the ownership to only tomcat that tomcat is the root of all files in that directory 

"chown -R tomcat:tomcat /opt/tomcat" 

i also start and stop tomcat with using this commands 
sudo -u tomcat JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 /opt/tomcat/bin/startup.sh ## starts 
sudo -u tomcat JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 /opt/tomcat/bin/shutdown.sh ## stops

after starting i open tomcat via my <ubuntu ip>:8080

cause its works with looking to tomcat/conf/server.xml where is exactly wrote which port will work

for any problems with firewall we can check ufw status / ufw allow 8080 for allowing connection 


DAY 2

i changed read the server.xml file to understand how it works, be **** i understand nothing ahahah change port number to 8081 reload the server and see what happens everything works fine


i installed sample.war application from tomcat docs, wget it to my tomcat folder and sudo mv it to webapps directory, as wrote in config/server.xml file
everything in webapp directory automate unpacked, i saw the sample directory in webapp already unpacked and open it using <ubuntu IP>:8080/sample
i saw there 2 links click at one its hello.jml with hello message there, and second link is for errors to see 500, 404 , 403 and so on, after it i checked the log file with using this code 
<sudo tail tomcat/logs/localhost_access_log.2026.12.14> and saw all logs with errors and success 
opened also for cause error <ubuntu IP>:8080/forfailure to check 404 error ahahah


DAY 3 (cause i done everything from day 2 really quick i started the day 3 in day 2)

this part is really helpful for future cause i created whole service which my systemd is controls, 

for finding right paths i saw the command which shows name,version and path for java
<sudo update-java-alternatives -l> i see the output copy path and paste it to 
/etc/systemd/system/tomcat.service file with this code 
<
[Unit]
Description=Apache Tomcat
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_HOME=/opt/tomcat"
ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
>
at first we said that tomcat will start after network checking up or not
with type=forking we said him to create background daemonized process, i found this from google 

Use Type=forking: For older or third-party daemons that detach into the background by default and cannot easily be kept in the foreground.
others already understandble and dont necessary to explain
with these changes we need to reload our systemd that he could read new files and accept changes
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat 
we enable the tomcat with --now to configure that everything works and the service tomcat is enabled and ready for start, 
--now for default starting entry if we reload VM tomcat service will start with computer

after this manipulations we can use  tomcat service with sudo systemctl start,stop,reload commands thats it also we can check journalctl for exact tomcat 
for example using journalctl -u tomcat -n 50 will show last 50 lines of logs about tomcat service.

also i find the tomcat service <ps aux | grep tomcat> Kill it sudo kill -9 PID to check it starts or not after failure which i write in code, and yes everything works fine....... 


DAY4 the week 1 ending

today i do the job which i dont like chekc Logs casue they are too messy, but i need to have this skill, and at first i do manipulations with log analysys usage and quick readble outputs i take with good command which i find in google, i do breakings on purpose and see what happens in log files, also today i create dedicated user for manager-Ui manipulate with webapps by using only ui, i undeploy the sample application and redeploy it with using only UI, and the file which i attached to ui appears into my /opt/tomcat/webapp/sample(1)  


Manager is enabled in the lab only, restricted by IP, for learning. In production I would remove it and deploy through a CI/CD pipeline or Ansible, because it allows remote code deployment, is heavily targeted by scanners, and uses plain-text credentials.

****
Then open http://VM_IP:8080/manager/html and log in.

Do this in your lab only. In production you would never expose Manager like this, so note that in your README.
****
