# Diogo Tavares da Silva

[English](https://github.com/diogotavarestds/diogotavarestds/blob/main/README.md) | **Português**

**DevOps | Infraestrutura | Integração de Sistemas | Sustentação de Ambientes Críticos**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/diogo-tavares-da-silva-1a031026/)
[![ToggleMaster](https://img.shields.io/badge/ToggleMaster-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://github.com/orgs/FIAP-PosTech-DevOps/repositories?q=topic%3Atech-challenge-fiap)
[![AlertMonitoring](https://img.shields.io/badge/AlertMonitoring-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ProjetoDevSecOps/AlertMonitoring)

Profissional de TI com mais de 17 anos de experiência. Trabalho com CI/CD, servidores de aplicação, integrações entre sistemas e investigação de falhas em produção, com longa vivência em uma operação crítica do setor de logística. Conheço o caminho completo de uma aplicação: código, pipeline, servidor, banco de dados e suporte.

## O que eu faço

- **DevOps e CI/CD:** pipelines em Jenkins (Groovy) e GitHub Actions, versionamento, qualidade de código e gestão de artefatos.
- **Infraestrutura e middleware:** administração de Linux, Windows Server, Oracle WebLogic, Tomcat e Apache HTTP Server.
- **Integração e ERP:** sustentação de ambientes com Oracle JD Edwards, Oracle BPEL, EDI, Apache ActiveMQ e serviços Spring Boot.
- **Suporte e sustentação:** troubleshooting, análise de logs, consultas SQL, atuação em salas de crise, runbooks e planos de contingência.
- **Configuração e mudanças:** governança de releases, rastreabilidade entre ambientes e práticas de ITIL.

## Resultados

- Liderei e executei a migração dos repositórios do GitLab on-premises para o GitHub.
- Liderei e executei a migração do controle de versão de SVN para GitLab.
- Conduzi a governança de releases de várias squads, passando de publicações diárias para janelas semanais, com menos conflitos e incidentes após o deploy.
- Desenvolvi as pipelines de CI/CD em Groovy, com rastreabilidade de desenvolvimento a produção.

## Projetos em destaque

### [ToggleMaster](https://github.com/orgs/FIAP-PosTech-DevOps/repositories?q=topic%3Atech-challenge-fiap): infraestrutura, CI/CD e GitOps na AWS

Projeto em equipe da pós-graduação em DevOps e Arquitetura Cloud da FIAP. É uma plataforma de feature flags com 5 microsserviços em Go e Python, com ambientes de desenvolvimento, homologação e produção em Amazon EKS.

**O que a FIAP forneceu:** o código inicial dos 5 microsserviços.

**O que eu fiz:** adaptei os serviços, com testes, imagens Docker e pipelines, e desenvolvi a maior parte da infraestrutura como código, da esteira e do GitOps.

| Repositório | O que mostra |
|---|---|
| [toggle-master-infra](https://github.com/FIAP-PosTech-DevOps/toggle-master-infra) | Terraform modular (rede, EKS, bancos, mensageria) e workflows reutilizáveis do GitHub Actions |
| [toggle-master-gitops](https://github.com/FIAP-PosTech-DevOps/toggle-master-gitops) | Manifestos Kustomize e deploy com ArgoCD nos três ambientes |
| [toggle-master-backstage](https://github.com/FIAP-PosTech-DevOps/toggle-master-backstage) | Portal do desenvolvedor com Backstage |
| Microsserviços | [auth](https://github.com/FIAP-PosTech-DevOps/auth-service), [flag](https://github.com/FIAP-PosTech-DevOps/flag-service), [targeting](https://github.com/FIAP-PosTech-DevOps/targeting-service), [evaluation](https://github.com/FIAP-PosTech-DevOps/evaluation-service) e [analytics](https://github.com/FIAP-PosTech-DevOps/analytics-service): código da FIAP, adaptado |

- **Segurança na pipeline:** SonarQube Cloud, Snyk e Trivy, com bloqueio em vulnerabilidades críticas
- **Segredos:** OpenBao com External Secrets, e autenticação da pipeline na AWS por OIDC
- **Promoção entre ambientes:** a imagem validada em homologação é a mesma que vai para produção, com aprovação

### [AlertMonitoring](https://github.com/ProjetoDevSecOps/AlertMonitoring)

Aplicação que monitora URLs e portas TCP e envia alertas por e-mail quando um serviço cai. O foco do projeto é a esteira DevSecOps construída em torno dela, em laboratório on-premises.

- **Pipeline:** Jenkins, do checkout ao deploy
- **Segurança:** OWASP Dependency-Check, SonarQube com Quality Gate e Trivy, que interrompe a pipeline em falhas altas ou críticas
- **Entrega:** imagem Docker publicada no Nexus e deploy em Kubernetes
- **Aplicação:** Java 21 e Spring Boot

## Tecnologias

| Área | Ferramentas |
|---|---|
| CI/CD e versionamento | Jenkins, GitHub Actions, GitLab, Git, SonarQube, Nexus, Maven, Gradle |
| Infraestrutura | Linux, Windows Server, WebLogic, Tomcat, Apache, IIS, Docker, VMware, Proxmox |
| Integração | Oracle JD Edwards (sustentação), Oracle BPEL, EDI, ActiveMQ, Spring Boot, SoapUI |
| Bancos de dados | Oracle, PostgreSQL, SQL Server |
| Observabilidade e segurança | Zabbix, Grafana, AppDynamics, OWASP Dependency-Check, OWASP ZAP |
| Processos e scripts | ITIL, ServiceNow, Bash |
| Projetos e laboratórios | AWS (EKS), Kubernetes, Terraform, ArgoCD, Kustomize, Trivy, Snyk, Backstage |
| Conhecimentos complementares | Ansible, Azure, GCP, Python |

## Formação e certificações

- Pós-graduação em DevOps e Arquitetura Cloud, FIAP (em andamento)
- Graduação em Segurança Cibernética, Senac RS
- Oracle Cloud Infrastructure 2023
- AWS Academy Graduate: Cloud Foundations e Cloud Security Foundations
- Scrum Foundation Professional Certification
