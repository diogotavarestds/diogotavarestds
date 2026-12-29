# Diogo Tavares da Silva

**English** | [Português](https://github.com/diogotavarestds/diogotavarestds/blob/main/README.pt-BR.md)

**DevOps | Infrastructure | Systems Integration | Critical Environment Support**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/diogo-tavares-da-silva-1a031026/)
[![ToggleMaster](https://img.shields.io/badge/ToggleMaster-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://github.com/orgs/FIAP-PosTech-DevOps/repositories?q=topic%3Atech-challenge-fiap)
[![AlertMonitoring](https://img.shields.io/badge/AlertMonitoring-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ProjetoDevSecOps/AlertMonitoring)

IT professional with more than 17 years of experience. I work with CI/CD, application servers, systems integration and production troubleshooting, with a long track record in a critical logistics operation. I know the full path of an application: code, pipeline, server, database and support.

## What I do

- **DevOps and CI/CD:** pipelines in Jenkins (Groovy) and GitHub Actions, version control, code quality and artifact management.
- **Infrastructure and middleware:** administration of Linux, Windows Server, Oracle WebLogic, Tomcat and Apache HTTP Server.
- **Integration and ERP:** support for environments running Oracle JD Edwards, Oracle BPEL, EDI, Apache ActiveMQ and Spring Boot services.
- **Production support:** troubleshooting, log analysis, SQL queries, major incident response, runbooks and contingency plans.
- **Configuration and change management:** release governance, traceability across environments and ITIL practices.

## Results

- Led and carried out the migration of repositories from on-premises GitLab to GitHub.
- Led and carried out the version control migration from SVN to GitLab.
- Ran release governance for multiple squads, moving from daily releases to weekly windows, with fewer conflicts and post-deployment incidents.
- Developed the CI/CD pipelines in Groovy, with traceability from development to production.

## Featured projects

### [ToggleMaster](https://github.com/orgs/FIAP-PosTech-DevOps/repositories?q=topic%3Atech-challenge-fiap): infrastructure, CI/CD and GitOps on AWS

Team project from the postgraduate program in DevOps and Cloud Architecture at FIAP, a Brazilian technology university. It is a feature flag platform with 5 microservices in Go and Python, with development, staging and production environments on Amazon EKS.

**What FIAP provided:** the initial code of the 5 microservices.

**What I did:** I adapted the services, adding tests, Docker images and pipelines, and built most of the infrastructure as code, the delivery pipeline and the GitOps setup.

| Repository | What it shows |
|---|---|
| [toggle-master-infra](https://github.com/FIAP-PosTech-DevOps/toggle-master-infra) | Modular Terraform (network, EKS, databases, messaging) and reusable GitHub Actions workflows |
| [toggle-master-gitops](https://github.com/FIAP-PosTech-DevOps/toggle-master-gitops) | Kustomize manifests and ArgoCD deployments across the three environments |
| [toggle-master-backstage](https://github.com/FIAP-PosTech-DevOps/toggle-master-backstage) | Developer portal built with Backstage |
| Microservices | [auth](https://github.com/FIAP-PosTech-DevOps/auth-service), [flag](https://github.com/FIAP-PosTech-DevOps/flag-service), [targeting](https://github.com/FIAP-PosTech-DevOps/targeting-service), [evaluation](https://github.com/FIAP-PosTech-DevOps/evaluation-service) and [analytics](https://github.com/FIAP-PosTech-DevOps/analytics-service): FIAP code, adapted |

- **Pipeline security:** SonarQube Cloud, Snyk and Trivy, blocking on critical vulnerabilities
- **Secrets:** OpenBao with External Secrets, and pipeline authentication to AWS through OIDC
- **Promotion between environments:** the image validated in staging is the same one that goes to production, with approval

### [AlertMonitoring](https://github.com/ProjetoDevSecOps/AlertMonitoring)

Application that monitors URLs and TCP ports and sends email alerts when a service goes down. The focus of the project is the DevSecOps pipeline built around it, in an on-premises lab.

- **Pipeline:** Jenkins, from checkout to deployment
- **Security:** OWASP Dependency-Check, SonarQube with a Quality Gate, and Trivy, which stops the pipeline on high or critical findings
- **Delivery:** Docker image published to Nexus and deployed to Kubernetes
- **Application:** Java 21 and Spring Boot

## Technologies

| Area | Tools |
|---|---|
| CI/CD and version control | Jenkins, GitHub Actions, GitLab, Git, SonarQube, Nexus, Maven, Gradle |
| Infrastructure | Linux, Windows Server, WebLogic, Tomcat, Apache, IIS, Docker, VMware, Proxmox |
| Integration | Oracle JD Edwards (environment support), Oracle BPEL, EDI, ActiveMQ, Spring Boot, SoapUI |
| Databases | Oracle, PostgreSQL, SQL Server |
| Observability and security | Zabbix, Grafana, AppDynamics, OWASP Dependency-Check, OWASP ZAP |
| Processes and scripting | ITIL, ServiceNow, Bash |
| Projects and labs | AWS (EKS), Kubernetes, Terraform, ArgoCD, Kustomize, Trivy, Snyk, Backstage |
| Additional knowledge | Ansible, Azure, GCP, Python |

## Education and certifications

- Postgraduate program in DevOps and Cloud Architecture, FIAP (in progress)
- Undergraduate degree in Cybersecurity, Senac RS
- Oracle Cloud Infrastructure 2023
- AWS Academy Graduate: Cloud Foundations and Cloud Security Foundations
- Scrum Foundation Professional Certification
