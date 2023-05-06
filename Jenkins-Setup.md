# Jekins Setup

1. Run sudo  to update the package lists.

    `apt-get update`
1. Check Java

    `java -version`

1. To install jenkins
```
wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add 

sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list'

sudo apt-get update

sudo apt-get install jenkins 

```

1. Run  to check the status of the installation

`sudo service jenkins status`

1. Run the following commands to start Jenkins. 

```
sudo systemctl start jenkins
sudo systemctl status jenkins
```

1. Open localhost:8080

1. to retrieve Admin password

`sudo cat /var/lib/jenkins/secrets/initialAdminPassword`
