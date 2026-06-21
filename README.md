# 02240338_DSO101_GitNote

DSO101 Practical Report

Introduction
This report summarizes the learning activities and research conducted on Docker, LabEx, GitHub Actions, Render, and Jenkins. The objective of this practical session was to develop an understanding of modern software engineering practices, particularly those related to application deployment, automation, and DevOps workflows.

Throughout the session, several important concepts were explored, including:
•	Fundamentals of Docker and container management
•	Building and deploying Docker images
•	Essential Linux command-line operations
•	Creating automated deployment pipelines
•	Understanding modern DevOps tools and workflows
These technologies play a significant role in improving software development by simplifying application testing, deployment, and maintenance processes.


Learning Docker through KodeKloud
During the KodeKloud exercises, we gained practical knowledge of Docker and its core functionalities.

<img src= "DSO101/Screenshot 2026-04-28 162755.png">

The main commands and operations covered included:
•	Downloading Docker images from repositories
•	Listing available Docker images
•	Viewing active and inactive containers
•	Stopping running containers
•	Removing containers and images
•	Launching new containers

<img src="DSO101/Screenshot 2026-04-28 162221.png">
<img src="DSO101/Screenshot 2026-03-27 105430.png">
<img src="DSO101/Screenshot 2026-03-27 105415.png">
<img src="DSO101/Screenshot 2026-03-27 111309.png">

Important Docker Concepts
Several key Docker concepts were introduced:
•	Container ID (CID): A unique identifier assigned to each container.
•	docker ps -la: Displays all containers, including those that have stopped running.
•	docker run: Creates and starts a new container instance.
•	Exit Code 130: Indicates that a container was manually terminated, typically using Ctrl+C.
•	Detach Mode (-d): Allows containers to run in the background.
•	Attach Command: Connects a detached container back to the foreground terminal.


Building a Docker Image
The process of creating and deploying a Docker image involved the following steps:
1.	Create the application files on the local system.
2.	Create a project directory using:
3.	mkdir -p ~/myapp
4.	Create a Dockerfile using a text editor.
5.	Build the image using:
6.	docker build -t flaskapp .
7.	Run the container and map the required ports:
8.	docker run -p 8080:5000 flaskapp


Key Dockerfile Instructions
The Dockerfile included several important instructions:
•	FROM python:3.10-slim – Uses a lightweight Python image as the base environment.
•	WORKDIR /app – Defines the working directory within the container.
•	COPY . . – Transfers application files into the container.
•	RUN pip install flask – Installs Flask during image creation.
•	EXPOSE 8080 – Makes port 8080 available for network access.


Installing Flask
Flask was installed using Python's package management system, pip. Pip serves as a tool for downloading and managing external Python libraries.
Important points learned:
•	Pip stands for "Pip Installs Packages."
•	Flask can be installed using:
•	python3 -m pip install flask


•	The -m option instructs Python to execute the pip module directly.


Introduction to LabEx
LabEx is a hands-on learning platform designed to provide practical coding experience through interactive exercises. Instead of relying on video-based instruction, LabEx emphasizes direct engagement with coding environments and guided labs.
The platform offers:
•	Browser-based virtual environments
•	AI-assisted learning support
•	Automated validation of tasks
•	Structured learning pathways through Skill Trees
•	Thousands of practical exercises covering various technical topics


Linux Commands Practiced in LabEx
The following Linux commands were explored:
Command	Function
ls	Displays files and folders
cd	Navigates between directories
pwd	Shows the current directory path
mkdir	Creates new directories
cat	Displays file contents
whoami	Shows the current user
chmod	Modifies file permissions
chown	Changes file ownership
rm	Deletes files or directories


Research Activities
1. Deploying Docker Applications with Render
Render is a cloud hosting platform that supports containerized application deployment.
Research findings included:
•	GitHub repositories can be linked directly to Render.
•	Docker images hosted on Docker Hub can be deployed easily.
•	Automatic redeployment occurs whenever new code changes are pushed.
•	Deployment management becomes simpler and more efficient through automation.

<img src="DSO101/Screenshot 2026-04-24 131620.png">

2. Continuous Integration and Continuous Deployment Using GitHub Actions
GitHub Actions provides automation capabilities that support CI/CD workflows.
Key observations included:
•	Continuous Integration (CI) automatically validates code changes through testing.
•	Continuous Deployment/Delivery (CD) automates software releases after successful validation.
•	Workflow processes are triggered whenever code is pushed to GitHub.
•	Successful tests can automatically initiate deployment procedures.
•	Automation reduces manual intervention and minimizes human error.

3. Jenkins Fundamentals
Jenkins is a widely adopted open-source automation server used in DevOps environments.
The research covered:
•	Installation and configuration procedures for Jenkins.
•	Integration between Jenkins and GitHub repositories.
•	Automatic build execution upon code commits.
•	Creation of deployment pipelines that manage testing and release processes.
•	Reduction of repetitive manual tasks while improving delivery consistency.

<img src="DSO101/Screenshot 2026-04-07 150714.png">

4. Comparing Docker Containers and Virtual Machines
Docker Containers
•	Lightweight and resource-efficient.
•	Launch quickly with minimal overhead.
•	Share the host operating system.
•	Suitable for rapid development and deployment environments.
Virtual Machines
•	Operate with their own independent operating systems.
•	Offer stronger isolation between environments.
•	Require more system resources.
•	Typically have longer startup times.
Conclusion: Docker containers are generally preferred in modern development environments because they provide better performance and resource efficiency while maintaining portability.


Conclusion
This practical session offered valuable exposure to contemporary software development and deployment technologies. Through the use of platforms such as KodeKloud and LabEx, a strong foundation was established in Docker, Linux command-line operations, and DevOps methodologies.
The experience demonstrated how modern tools work together to automate software delivery processes and improve overall development efficiency.


Key Takeaways
Docker
•	Facilitates the creation, management, and deployment of containerized applications.
•	Provides improved speed and resource utilization compared to traditional virtual machines.
Linux
•	Developed essential command-line skills through practical exercises.
•	Forms a critical component of system administration and software development.
GitHub Actions
•	Showed the benefits of automation within software development workflows.
•	Supports efficient implementation of CI/CD practices.
Render
•	Simplifies application hosting through integration with GitHub and Docker Hub.
•	Enables streamlined deployment processes.
Jenkins
•	Demonstrated the value of automation in DevOps operations.
•	Supports reliable application building, testing, and deployment.
Flask and Python
•	Provided experience in developing a simple web application.
•	Demonstrated how applications can be packaged and deployed using Docker.


Final Reflection
The practical activities highlighted the interconnected nature of modern DevOps tools and software deployment platforms. Understanding and mastering these technologies will significantly enhance the ability to develop, test, deploy, and maintain applications in professional software engineering environments.

