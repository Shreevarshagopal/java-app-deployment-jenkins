# 🚀 Automated Java Web Application Deployment Using Jenkins CI/CD

<p align="center">
  <b>End-to-End CI/CD Automation | AWS EC2 | Jenkins | Maven | GitHub | Apache Tomcat</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-red?logo=jenkins" />
  <img src="https://img.shields.io/badge/Java-Application-blue?logo=openjdk" />
  <img src="https://img.shields.io/badge/Maven-Build%20Tool-C71A36?logo=apachemaven" />
  <img src="https://img.shields.io/badge/GitHub-Version%20Control-black?logo=github" />
  <img src="https://img.shields.io/badge/Tomcat-10-yellow?logo=apachetomcat" />
  <img src="https://img.shields.io/badge/Linux-Server-FCC624?logo=linux" />
</p>

---

## 📌 Project Overview

This project demonstrates an end-to-end **Continuous Integration and Continuous Deployment (CI/CD) pipeline** for automating the deployment of a Java web application to a remote Apache Tomcat server.

The solution uses Jenkins to automate the application build and deployment process, Maven for build management, GitHub for source code management, and AWS EC2 to host the Jenkins and Tomcat servers.

Instead of manually building and transferring application files, the CI/CD pipeline automates the process of retrieving source code, generating a deployable WAR file, and deploying it to a remote Tomcat server.

The primary objective is to understand how CI/CD automation works in a real-world cloud-based DevOps environment.

## 🏗️ Architecture

The project follows a simple CI/CD architecture where GitHub acts as the source code repository, Jenkins manages the pipeline, Maven builds the application, and Apache Tomcat hosts the deployed application.

```text
          Developer
              |
              |
        Push Code
              |
              ▼
        GitHub Repository
              |
              |
       Jenkins Pipeline
        (AWS EC2 - 1)
              |
              ▼
        Source Code Checkout
              |
              ▼
         Maven Build
              |
              ▼
       Generate WAR File
              |
              ▼
      Remote Deployment
              |
              ▼
       Apache Tomcat
        (AWS EC2 - 2)
              |
              ▼
       Java Web Application
          Accessible
```

## 🛠️ Technologies & Tools

| Technology | Description |
|---|---|
| AWS EC2 | Provides cloud-based virtual servers |
| Jenkins | Automates the CI/CD pipeline |
| Java | Application development |
| Maven | Application build and dependency management |
| Git | Version control |
| GitHub | Source code repository |
| Apache Tomcat 10 | Hosts the Java web application |
| Linux | Server administration and configuration |
| SSH | Secure remote server communication |

## ☁️ AWS Infrastructure

The project uses two AWS EC2 instances to separate the CI/CD server from the application server.

### 1. Jenkins Server

- Hosted on an AWS EC2 instance.
- Jenkins installed and configured.
- Git and Maven configured for source code management and application builds.
- Responsible for executing the CI/CD pipeline.

### 2. Remote Tomcat Server

- Hosted on a separate AWS EC2 instance.
- Apache Tomcat 10 installed and configured.
- Receives the generated WAR file from Jenkins.
- Deploys and hosts the Java web application.

## ⚙️ CI/CD Pipeline Workflow

The deployment process consists of the following stages:

### Stage 1: Source Code Management

- Java web application source code is maintained in GitHub.
- Git is used for version control.
- Jenkins connects to the GitHub repository to retrieve the application source code.

### Stage 2: Jenkins Pipeline Execution

- Jenkins executes the configured CI/CD pipeline.
- Pipeline stages automate the build and deployment workflow.
- Jenkins manages the execution of each stage.

### Stage 3: Maven Build

- Maven is used to build the Java web application.
- Dependencies are managed through the Maven configuration.
- The application is packaged into a WAR (Web Application Archive) file.

**Build command:**

```bash
mvn clean package
```

### Stage 4: Remote Deployment

- Jenkins connects to the remote Tomcat EC2 instance.
- The generated WAR file is transferred to the remote server.
- The application is deployed to the Apache Tomcat deployment directory.

### Stage 5: Application Verification

- Apache Tomcat runs the deployed Java web application.
- The application is accessed through the EC2 public IP address and configured Tomcat port.
- Deployment is verified by checking the application response in a web browser.

## 🔄 CI/CD Pipeline Summary

| Stage | Activity | Tool |
|---|---|---|
| 1 | Source Code Management | GitHub |
| 2 | Pipeline Execution | Jenkins |
| 3 | Source Code Checkout | Git |
| 4 | Application Build | Maven |
| 5 | WAR File Generation | Maven |
| 6 | Remote File Transfer | SSH |
| 7 | Application Deployment | Apache Tomcat |
| 8 | Application Verification | Web Browser |

## 📂 Project Structure

The repository contains the Java web application source code and the configuration files required for the build and deployment process.

```text
Java-App-Deployment-Jenkins/
│
├── src/
│   └── main/
│       └── webapp/
│           └── index.jsp
│
├── pom.xml
├── Jenkinsfile
└── README.md
```

*Note: This is an illustrative project structure. Adjust it to match your actual repository files.*

## 🎯 Project Objectives

- Implement a CI/CD pipeline using Jenkins.
- Automate Java application builds using Maven.
- Integrate GitHub with Jenkins.
- Configure communication between separate AWS EC2 instances.
- Perform remote deployment to Apache Tomcat.
- Understand application deployment in a cloud-based environment.

## 💡 Key Learnings

Through this project, I gained practical exposure to:

- Jenkins pipeline creation and execution.
- GitHub repository integration.
- Maven-based Java application builds.
- WAR file generation and deployment.
- Apache Tomcat installation and configuration.
- AWS EC2 instance management.
- Linux commands and remote server administration.
- SSH-based communication between servers.
- Troubleshooting build and deployment issues.

## 🔮 Future Enhancements

- Integrate GitHub webhooks for automatic pipeline triggering.
- Implement automated application testing.
- Add SonarQube for code quality analysis.
- Integrate Docker for containerized deployment.
- Implement monitoring and logging for application health.

## 👩‍💻 Author

**Shreevarsha Gopal**

DevOps & Cloud Enthusiast

GitHub: [Shreevarshagopal](https://github.com/Shreevarshagopal)

---

<p align="center">
  <b>Learning by Building | Automating with DevOps | Deploying on AWS ☁️</b>
</p>