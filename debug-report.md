#  Debug Report – DevOps Test Project

This document outlines issues encountered during setup and deployment, along with their solution.
##  Issue : Docker Permission Denied

Error:
permission denied while connecting to Docker daemon

Solution:

sudo usermod -aG docker $USER  
newgrp docker  

---

##  Issue : SSH Key Not Found

Error:
cat ~/.ssh/id_rsa: No such file or directory

Cause:
SSH key pair was not generated.

Solution:

ssh-keygen -t ed25519 -C "your_email@example.com"

---

## Issue : GitHub Authentication Failed

Cause:
GitHub no longer supports password authentication.

Solution:
Generated a Personal Access Token (PAT) and used it instead of password.

---

##  Issue : GitHub Actions SSH Failure

Cause:
Required secrets were not configured.

Solution:
Added the following GitHub repository secrets:

- EC2_HOST  
- EC2_USER  
- EC2_SSH_KEY

##  Issue : Container Build Issues

Cause:
Incorrect Docker configuration or missing dependencies.

Solution:

docker-compose up -d --build  

---

##  Lessons Learned

- Always verify service installation  
- Use logs for debugging (docker logs)  
- Manage secrets properly in CI/CD  
- Ensure correct networking and port configuration  

---

##Final Status

- Application successfully deployed  
- Nginx reverse proxy working  
- Docker containers running  
- CI/CD pipeline operational  

---

##  Conclusion

All issues were resolved successfully, resulting in a stable and production-ready deployment.
