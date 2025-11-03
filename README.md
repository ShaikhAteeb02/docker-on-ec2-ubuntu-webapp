# Deploy Docker on AWS EC2 Ubuntu and Run a Web App

Comprehensive guide for deploying Docker on an Ubuntu-based AWS EC2 instance, configuring secure access, and running a containerized Apache web application.

---

## Features

- Automated EC2 provisioning using the AWS Console
- Installation and verification of Docker Engine and Docker Compose
- Secure access setup with custom Security Groups for SSH and HTTP
- Launching and managing Ubuntu-based containers
- Running and exposing Apache web server inside a Docker container

---

## Architecture Overview

This project provisions an Ubuntu 24.04 LTS EC2 instance on AWS, secured by custom security groups. It installs Docker Engine and Docker Compose, and uses Docker to run a Linux container with Apache web server. The containerized web app is exposed via mapped host ports, making it accessible over the public IP of the EC2 instance. 

- **EC2 Instance**: Hosts Ubuntu and Docker, secured by firewall rules.
- **Security Groups**: Allow SSH (22) and HTTP (80) traffic.
- **Docker**: Provides isolated runtime for Linux containers.
- **Apache in Container**: Runs as the web server serving a demo page.

---

## Setup Instructions

1. **Launch EC2 Instance**
    - Choose Ubuntu 24.04 LTS AMI, t3.micro type.
    - Assign or create a key pair.
    - Configure Security Group: allow SSH (22) from your IP, HTTP (80) from anywhere.
2. **Connect via SSH**
    - Use the key pair with the `ssh` command to log in as `ubuntu`.
3. **Install Docker**
    - Update package lists: `sudo apt update && sudo apt upgrade -y`
    - Install Docker: `sudo apt install -y apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release`
    - Add Docker repo and GPG, install Docker and Compose plugins.
    - Enable and start: `sudo systemctl enable --now docker`
    - Test install: `docker --version`, `docker run hello-world`
4. **Run a Docker Container**
    - Launch container: `sudo docker run -itd --name webapp -p 80:80 ubuntu`
    - Access container: `sudo docker exec -it webapp bash`
    - Inside, install Apache2: `apt update && apt install -y apache2`
    - Replace web root: `echo "<h1>Hello from Apache inside container</h1>" > /var/www/html/index.html`
    - Start Apache: `service apache2 start`
    - Exit container.
5. **Test the Web App**
    - Open the EC2 instance's public IP in your browser to view the demo site.

---

> For questions or collaborations, connect via the links below.

<p align="center">
  <a href="https://github.com/ShaikhAteeb02">
    <img src="https://img.shields.io/badge/GitHub-Profile-black?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/ateeb-ahmed-shaikh-932234192/">
    <img src="https://img.shields.io/badge/LinkedIn-Profile-blue?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>
