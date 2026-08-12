# 🔐 EntraID-IAM-Lab with Terraform

## 📌 Overview
This project demonstrates the implementation of Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) on EntraID using Terraform. It follows the principle of least privilege to secure organizational resources.

## 📐 Architecture
## 🛠️ Stack & Tools
* **Infrastructure as Code:** Terraform
* **Cloud Provider:** EntraId (IAM, Organizations)
* **CI/CD & Security:** GitHub Actions, GitLeaks

## ⚙️ Features
* RBAC policy implementation for Admin, Developer, and Auditor roles.
* ABAC rules based on department tags.
* Automated code validation via GitHub Actions.

## 🧪 How to Run
```bash
git clone [https://github.com/Djeffi/EntraID-IAM-Lab.git](https://github.com/Djeffi/EntraID-IAM-Lab.git)
cd seu-repositorio
terraform init
terraform plan
