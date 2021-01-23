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

3. Install Jenkins

# Jenkins Setup
- Configure Jenkins to run bash

# Generating SSH Keys
1. Generate SSH Key on BBB

2. Generate SSH Key on NUC

3. Generate SSH Key on aws server as 'Jenkins' user

4. Copy SSH Keys into github

Todo:
run git submodule sync or add it to the jenkinsfile(?). change jenkins to use /bin/bash
