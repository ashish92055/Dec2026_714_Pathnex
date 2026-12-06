# Day 06 — DEBUG DAY

Fix these broken files:

## Ansible (broken)- fixed

---
- name: Install nginx
  hosts: all
  become: yes
  tasks:
    - name: Install nginx
      yum:
        name: nginx
        state: present


## Terraform (broken)- fixed

resource "aws_instance" "BrokenEC2" {
  ami           = "ami-0xyz"
  instance_type = "t2.micro"

  tags = {
    Name = "Broken"
  }
}

## Kubernetes (broken) - fixed

apiVersion: v1
kind: Pod
metadata:
  name: pathnex
spec:
  containers:
    - name: app
      image: nginx



#  Debugging Pipelines
## Jenkins Pipeline — Debugging
You will learn how to **fix broken stages and handle errors - fixed**

pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Pathnex/sample-java-app.git'
            }
        }
        stage('Build') {
            steps {
                sh '''
                set -e
                mvn clean compile || { echo "Compile failed"; exit 1; }
                '''
            }
        }
        stage('Test') {
            steps {
                sh '''
                set -e
                mvn test || { echo "Tests failed"; exit 1; }
                '''
            }
        }
    }
    post {
        failure {
            echo "Pipeline failed. Check the stage logs above for details."
        }
    }
}

## GitLab CI — Debugging
You will learn how to **handle job failures and exit codes - fixed**

stages:
  - build
  - test

build:
  stage: build
  image: maven:3.8.1-jdk-17
  script:
    - git clone https://github.com/Pathnex/sample-java-app.git
    - cd sample-java-app
    - mvn clean compile || { echo "Compile failed"; exit 1; }
  artifacts:
    paths:
      - sample-java-app/
    expire_in: 1 hour

test:
  stage: test
  image: maven:3.8.1-jdk-17
  dependencies:
    - build
  script:
    - cd sample-java-app
    - mvn test || { echo "Tests failed"; exit 1; }