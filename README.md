#  DevOps Test Project – Next.js + MySQL + Docker + Nginx

## Project Overview
This project demonstrates a complete DevOps workflow by deploying a Next.js application with a MySQL database using Docker, Nginx, and GitHub Actions on an server.

---

##    Architecture

User → Nginx → Next.js App → MySQL Database

---

## Tech Stack

- Frontend: Next.js
- Backend: Node.js (Next.js API routes)
- Database: MySQL
- Containerization: Docker & Docker Compose
- Web Server: Nginx
- CI/CD: GitHub Actions
- Cloud: AWS EC2 (Ubuntu)

---

## Project Structure

nextjs-mysql-example/
│
├── app/                  
├── nginx/                
├── docker-compose.yml    
├── Dockerfile            
├── README.md             
├── debug-report.md       


---

## Setup Instructions

### Clone Repository

git clone https://github.com/Muurtaja/nextjs-mysql-example
cd nextjs-mysql-example

---

### Install Docker & Docker Compose

sudo apt update  
sudo apt install docker.io docker-compose -y  
sudo systemctl enable docker  
sudo systemctl start docker  

---

### Run Application

docker-compose up -d --build

---

### Access Application

http://<your-ec2-public-ip>

---

## Nginx Configuration

Nginx acts as a reverse proxy and routes incoming HTTP traffic to the Next.js application container.

---

## SSL Setup (Certbot)

sudo apt install certbot python3-certbot-nginx -y  
sudo certbot --nginx  

---

##  CI/CD Pipeline (GitHub Actions)

Workflow:

1. Push code to GitHub
2. GitHub Actions triggers pipeline
3. Connects to EC2 via SSH
4. Pulls latest code
5. Rebuilds Docker containers
6. Restarts application

---

## Secrets Used

- EC2_HOST  
- EC2_USER  
- EC2_SSH_KEY  

---

##  Screenshots

Screenshots are available in the `screenshots/` folder.

---

##  Health Check

Endpoint:

/health

Returns application status in JSON format.

---

## Troubleshooting

Check logs:

docker-compose logs -f  

Restart services:

docker-compose down  
docker-compose up -d  

---

## Future Improvements

- Infrastructure as Code using Terraform  
- Use AWS RDS instead of local MySQL  
- Add monitoring (Prometheus + Grafana)  
- Implement Blue-Green Deployment  

---

##Author

Thasneef Mohamed  
DevOps Engineer
