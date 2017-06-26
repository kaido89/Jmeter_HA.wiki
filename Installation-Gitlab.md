<h5>Installation of Gitlab on one of the PCS (In my case: on Slave 2 Centos)<br></h5>
1-Before this change the jenkins port 8080 to 8081 (In my case: on Slave 2 Centos)<br>

```
# sudo systemctl stop jenkins
# sudo vi /etc/sysconfig/jenkins
```

2-On line 56 change `JENKINS_PORT="8080"` to `JENKINS_PORT="8081"`<br>
```
# sudo systemctl start jenkins
```
3-Follow Gitlab installation guide on this <a href="https://about.gitlab.com/installation/#centos">Link</a> or the instructions bellow:</br>
3a)--Install and configure necessary dependencies<br>

```
# sudo yum install curl policycoreutils openssh-server openssh-clients
# sudo systemctl enable sshd
# sudo systemctl start sshd
# sudo yum install postfix
# sudo systemctl enable postfix
# sudo systemctl start postfix
# sudo firewall-cmd --permanent --add-service=http
# sudo systemctl reload firewalld
```

3b)--Add the GitLab package server and install the package:<br>

```
# curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
# sudo yum install gitlab-ce
```

3c)--Configure and start GitLab<br>

```
# sudo gitlab-ctl reconfigure
```

3d)--Open the Browser on `http:localhost`<br>
3e)--Change the Password<br>
3f)--Login with user "root" and the "new Password"<br>