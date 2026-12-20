Pgm1
sudo apt update
sudo apt upgrade -y
sudo apt install openjdk-11-jdk -y
java -version
javac -version
sudo apt install maven -y
mvn -version
sudo apt install gradle -y
gradle -v

pgm2
mvn -version
mvn!archetype:generate!-DgroupId=com.example!
-DartifactId=MyMavenApp!
-DarchetypeArtifactId=maven-archetype
-quickstart -DinteractiveMode=falsecd MyMavenApp
ls
ls -R
cat pom.xml
nano pom.xml
mvn compile
mvn test
mvn package
ls target
mvn clean
ls

pgm3
gradle -v
mkdir HelloGradle
cd HelloGradle
gradle init --type java-application
ls
ls -R
cat build.gradle
nano build.gradle
gradle build
gradle run
gradle hello
ls build/libs
./gradlew hello















Pgm4
Part a
Mvn!archetype:generate!-DgroupId=com.example
!-DartifactId=HelloMaven!-DarchetypeArtifactId=maven
-archetype-quickstart -DinteractiveMode=false
cd HelloMaven
pwd
ls -R
cat pom.xml
mvn package
java -cp target/HelloMaven-1.0-SNAPSHOT.jar com.example.App

part b
cd ..
mkdir HelloMavenGradle
cd HelloMavenGradle
gradle init --type java-application
mkdir -p src/main/java/com/example
cp ../HelloMaven/src/main/java/com/example/
!!App.java src/main/java/com/example/
find src/main/java -name "*.java"
rm src/main/java/App.java
gradle build
gradle run

pgm 5
sudo apt update
sudo apt upgrade -y
sudo apt install fontconfig openjdk-21-jdk -y
java -version
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc !!
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" 
!!https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/
!!apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
http://localhost:8080














pgm6
sudo systemctl start jenkins
sudo systemctl status jenkins
java -version
mvn -version
git --version
cd ~/HelloMaven
ls
git init
git add .
git commit -m "Initial Maven project"
git remote add origin https://github.com/
!!YOUR_USERNAME/HelloMaven.git
git branch -M main
git push -u origin main

pgm7
sudo apt update
sudo apt upgrade -y
sudo apt install ansible -y
ansible --version
mkdir Ansible-Experiment
cd Ansible-Experiment
nano hosts.ini
ansible -i hosts.ini local --list-hosts
nano setup.yml
ansible-playbook -i hosts.ini setup.yml
curl --version
ls

phm8
sudo systemctl start jenkins
java -version
mvn -version
ansible --version
git --version
cd ~/HelloMaven
ls
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/
!!/YOUR_USERNAME/HelloMaven.git
git branch -M main
git push -u origin main
sudo mkdir -p /opt/deployment
sudo chown jenkins:jenkins /opt/deployment
sudo mkdir -p /var/lib/jenkins/ansible
sudo chown -R jenkins:jenkins /var/lib/jenkins/ansible
sudo nano /var/lib/jenkins/ansible/hosts.ini