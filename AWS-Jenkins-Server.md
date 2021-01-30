# AWS Server Setup for Jenkins:

1. Create an EC2 Instance

Choose (Free) Ubuntu 20.04

Security Configuration:
For Jenkins:
- Custom TCP, port 8080

For Tinc:
- Custom TCP, port 655
- Custom UDP, port 655

2. Install Java

sudo apt install default-jre

3. Install Jenkins

wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
    /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins

# Jenkins Setup
- Configure Jenkins to run bash

# Tinc Setup
https://www.digitalocean.com/community/tutorials/how-to-install-tinc-and-set-up-a-basic-vpn-on-ubuntu-18-04



# Generating SSH Keys
1. Generate SSH Key on BBB

2. Generate SSH Key on NUC

3. Generate SSH Key on aws server as 'Jenkins' user

4. Copy SSH Keys into github

Todo:
run git submodule sync or add it to the jenkinsfile(?). change jenkins to use /bin/bash
