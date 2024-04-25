Welcome to the Jenkins wiki!

Installation of Jenkins:-

vim script.sh(Copy paste below script)
------------------------------------------
#STEP:1-install java latest version
sudo apt-get update
sudo apt install default-jdk -y

#STEP:2-install git
sudo apt install git -y

#STEP:3-install jenkins
sudo curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
    /usr/share/keyrings/jenkins-keyring.asc > /dev/null
  echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
    https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
    /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get install jenkins -y

------------------------------------------
sudo sh script.sh
NOTE: if this script throw any error ther run it again.
=================================================================

for password: sudo cat /var/lib/jenkins/secrets/initialAdminPassword

############################################################################

Maven
####################################################
RUN MANUALLY:
-------------------------------
If you are running as ec2-user:
-------------------------------
Instlling your desired maven version in particular path:
# Download Maven
wget https://apache.osuosl.org/maven/maven-3/3.9.5/binaries/apache-maven-3.9.5-bin.tar.gz

# Extract the archive:
tar xzvf apache-maven-3.9.5-bin.tar.gz

# Move Maven to /opt directory (optional):
sudo mv apache-maven-3.9.5 /opt

# Set environment variables (optional):
export M2_HOME=/opt/apache-maven-3.9.5
export PATH=$M2_HOME/bin:$PATH

# Verify installation
mvn -v

NOTE:above process dont work when you run commands in ec2-user and tried mvn -v in root user and vice-versa
if you want to check the version then run below command.

/opt/apache-maven-3.9.5/bin/mvn -v
==========================================

if you are running as ROOT user:
RUN MANUALLY:

Instlling your desired maven version in particular path:
# Download Maven
wget https://apache.osuosl.org/maven/maven-3/3.9.5/binaries/apache-maven-3.9.5-bin.tar.gz

# Extract the archive:
tar xzvf apache-maven-3.9.5-bin.tar.gz

# Move Maven to /opt directory (optional):
sudo mv apache-maven-3.9.5 /opt

# Set environment variables:
vim ~/.bashrc (copy paste below command)

export M2_HOME=/opt/apache-maven-3.9.5
export PATH=$M2_HOME/bin:$PATH

#Run
source ~/.bashrc

# Verify installation
mvn -v

NOTE:above process dont work when you run commands in ec2-user and tried mvn -v in root user and vice-versa
if you want to check the version then run below command.

/opt/apache-maven-3.9.5/bin/mvn -v

####################################################################
                             ### **Nexus**
####################################################################
# Create vm with e2 medium, 30 gb, Ubuntu-OS
----------------------------------------------------
vim nexus.sh
----------------------------------------------------
sudo apt update && sudo apt upgrade -y
sudo apt install openjdk-8-jdk -y
sudo mkdir /app && cd /app
sudo wget https://download.sonatype.com/nexus/3/nexus-3.67.1-01-java8-unix.tar.gz
sudo tar -xvf nexus-3.67.1-01-java8-unix.tar.gz
sudo mv nexus-3.67.1-01 nexus
sudo useradd nexus
sudo passwd nexus
sudo chown -R nexus:nexus /app/nexus
sudo chown -R nexus:nexus /app/sonatype-work
echo 'run_as_user="nexus"' | sudo tee /app/nexus/bin/nexus.rc
----------------------------------------------------
sh nexus.sh
----------------------------------------------------
Run manually:

/app/nexus/bin/nexus start
/app/nexus/bin/nexus status

###################################################################
### ###Tomcat
###################################################################

sudo apt install default-jdk -y
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.19/bin/apache-tomcat-10.1.19.tar.gz
tar -zxvf apache-tomcat-10.1.19.tar.gz
sed -i '56  a\<role rolename="manager-gui"/>' apache-tomcat-10.1.19/conf/tomcat-users.xml
sed -i '57  a\<role rolename="manager-script"/>' apache-tomcat-10.1.19/conf/tomcat-users.xml
sed -i '58  a\<user username="tomcat" password="tomcat" roles="manager-gui, manager-script"/>' apache-tomcat-10.1.19/conf/tomcat-users.xml
sed -i '59  a\</tomcat-users>' apache-tomcat-10.1.19/conf/tomcat-users.xml
sed -i '56d' apache-tomcat-10.1.19/conf/tomcat-users.xml
sed -i '21d' apache-tomcat-10.1.19/webapps/manager/META-INF/context.xml
sed -i '22d'  apache-tomcat-10.1.19/webapps/manager/META-INF/context.xml
sh apache-tomcat-10.1.19/bin/startup.sh

PASSWORD=USERNAME=tomcat

