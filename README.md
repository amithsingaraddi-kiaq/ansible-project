# Ansible Assignment
 
Automation of tool installation using Ansible on Ubuntu.
 
## Setup
- Ansible installed with pipx
- Target: my own laptop (localhost) over SSH
- Files: inventory.ini, ansible.cfg
 
## Playbooks
| Task | Playbook | Tool |
|------|----------|------|
| 1 | inventory.ini, ansible.cfg | Inventory and SSH |
| 2 | playbooks/docker.yml | Docker and Docker Compose |
| 3 | playbooks/nginx.yml | Nginx |
| 4 | playbooks/jenkins.yml | Jenkins (port 8080) |
| 5 | playbooks/harbor.yml | Harbor (port 8081) |
| 6 | playbooks/vault.yml | HashiCorp Vault (port 8200) |
| 7 | playbooks/sonarqube.yml | SonarQube (port 9000) |
| 8 | playbooks/monitoring.yml | Prometheus (9090) and Grafana (3000) |
 
## How to run
ansible all -m ping
ansible-playbook playbooks/docker.yml
(use the same command for the other playbooks)
 
## Screenshots
See the screenshots folder.
