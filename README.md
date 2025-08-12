\# DevOps Task 3 – Provisioning NGINX with Terraform and Docker



\## Objective

Use Terraform to provision an NGINX container on Docker locally.



\## Tools

\- Terraform v1.12.2

\- Docker Desktop (Windows)

\- PowerShell



\## Steps performed

1\. terraform init 

2\. terraform apply (typed yes)  

3\. Verified with docker ps  

4\. Opened http://localhost:8080 to check NGINX



\## Screenshots

\- terraform-init.png

\- terraform-apply.png

\- docker-ps.png

\- nginx-browser.png (optional)



To display screenshots in the README, use 

!\[Terraform init](screenshots/terraform-init.png)  

!\[Terraform apply](screenshots/terraform-apply.png)  

!\[Docker ps](screenshots/docker-ps.png)  

!\[NGINX page](screenshots/nginx-browser.png)



\## How to run

```bash

terraform init

terraform apply

\# then open http://localhost:8080

