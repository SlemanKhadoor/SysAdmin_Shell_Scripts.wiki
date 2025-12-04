### Use root user when running the following commands

### Keep your package repository up to date:
use root user when running the following commands

yum update -y

### Install Java (OpenJDK 11)

yum install java-11-openjdk
java -version 

### Create a Dedicated Tomcat User

sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat

### Download Tomcat

wget https:// link of the tar.gz core binary distribution from the official website

### Keep in mind each Server version needs specific JDK version

### Extract and Install Tomcat

sudo mkdir /opt/tomcat
sudo tar -xzf apache-tomcat-x.x.x.tar.gz -C /opt/tomcat --strip-components=1
<br>sudo chown -R tomcat:tomcat /opt/tomcat
<br>sudo sh -c 'chmod +x /opt/tomcat/bin/*.sh'

### Configure Tomcat as a systemd Service
### Reload the systemd manager, start, and enable Tomcat

systemctl daemon-reload
<br>systemctl start tomcat
<br>systemctl enable tomcat
<br>systemctl status tomcat

