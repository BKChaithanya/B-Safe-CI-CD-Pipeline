# B-Safe Healthcare CI/CD Pipeline

## Project Objective
Automate the build, testing, containerization,
and deployment of a healthcare demo application.

## Technologies
- AWS EC2
- Ubuntu
- Jenkins
- Docker
- Git
- GitHub
- Python Flask
- Pytest
- Docker Hub

## Application URLs
- Home: http://EC2_PUBLIC_IP/
- Health: http://EC2_PUBLIC_IP/health

## CI/CD Process
1. Pull source code from GitHub.
2. Build Docker image.
3. Execute automated tests.
4. Push image to private Docker Hub.
5. Deploy application.
6. Clean up temporary resources.
