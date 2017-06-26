<h5>Installation of Jenkins on all PCS</h5>
1-<a href="https://jenkins.io/download/">Download Jenkins</a> (In my case it was jenkins-2.7.4-1.1.noarch.rpm)<br>
2-Install the Jenkins on Master, Slave 1 and Slave 2<br>
    
```
# sudo rpm -Uvh jenkins-2.7.4-1.1.noarch.rpm
# sudo yum update
# sudo systemctl enable jenkins
# sudo systemctl start jenkins
```
3-Open the Jenkins on the Browser (Chrome/Firefox)<br>
3a)--In the URL `localhost:8080`<br>
3b)--In terminal copy the text<br>
```
# sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
3c)--Paste the previous content on the Browser [Appears on Screen Unlock Jenkins] and Continue on.<br>
3d)--Click on the close "x" button, near "Getting Started" text<br>
3e)--Click on Start using Jenkins<br>
3f)--Select admin text on top right corner<br>
3g)--Click on configure left menu<br>
3h)--Change "Full Name" and "Password" and Click Save<br>
