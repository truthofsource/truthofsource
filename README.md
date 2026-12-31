<h1 align="center">Kingsley Oku</h1>

<p align="center">
  <strong>Cloud Engineering · Identity &amp; Access · Networking · DevSecOps</strong>
</p>

<p align="center">
  I build and operate cloud platforms that connect identity, networking, infrastructure and business applications.
  My work focuses on secure access, repeatable delivery and practical systems that make everyday operations easier.
</p>

<p align="center">Nashville, Tennessee · Azure &amp; AWS</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kingsley-oku-783a113b5/">LinkedIn</a> ·
  <a href="mailto:kingsleycoku@gmail.com">kingsleycoku@gmail.com</a>
</p>

## Featured Projects

| Project | Focus |
| --- | --- |
| [Microsoft Entra Enterprise Application SSO and Role-Based Access](https://github.com/truthofsource/entra-workforce-application-sso) | Set up workforce single sign-on and verify who can read a protected API. |
| [SailPoint IdentityIQ Access Governance](https://github.com/truthofsource/sailpoint-identityiq-access-governance) | Review conflicting invoice roles and verify the resulting access in Active Directory. |
| [CyberArk Privileged Access and Recovery](https://github.com/truthofsource/cyberark-privileged-access-and-recovery) | Verify Safe permissions, review recorded privileged sessions, and check an isolated Digital Vault restore. |
| [Azure Hub-and-Spoke Networking](https://github.com/truthofsource/azure-hub-spoke-networking) | Network layout, private access and DNS troubleshooting. |
| [Sentinel Detection & Incident Response](https://github.com/truthofsource/azure-sentinel-detection-and-incident-response) | Application logs, detections and incident handling. |
| [Azure DevSecOps CI/CD Security Scanning with Trivy, Checkov, TruffleHog and OWASP ZAP](https://github.com/truthofsource/azure-devsecops-security-scanning) | Scan secrets, infrastructure, container images and signed-in application routes before release. |
| [Artifact Promotion & Verified Release](https://github.com/truthofsource/azure-artifact-promotion-and-release) | Build once, verify exact packages and prepare rollback. |
| [Azure SQL Backup & Point-in-Time Recovery](https://github.com/truthofsource/azure-sql-backup-and-recovery) | Restore a database to an earlier point in time and validate recovery in isolation. |
| [Hybrid Hub-and-Spoke Networking with AWS Transit Gateway and Site-to-Site VPN](https://github.com/truthofsource/aws-hybrid-transit-gateway) | Trace a private HTTP request and verify spoke isolation after a route change. |
| [Building a RHEL 9 Golden AMI with EC2 Image Builder](https://github.com/truthofsource/aws-rhel-golden-ami) | Build and test a RHEL 9 AMI with EC2 Image Builder and verify its backing snapshot. |

## Projects by cloud and domain

[Azure](#azure-projects) · [AWS](#aws-projects) · [Hybrid identity](#hybrid-identity-projects) · [SailPoint](#sailpoint-projects) · [CyberArk](#cyberark-projects)

### Azure projects

#### Identity and Access

| Project | Focus |
| --- | --- |
| [Microsoft Entra Enterprise Application SSO and Role-Based Access](https://github.com/truthofsource/entra-workforce-application-sso) | Register the portal and API, assign users and groups to app roles, and verify allowed and denied access. |

#### Networking

| Project | Focus |
| --- | --- |
| [Azure Hub-and-Spoke Networking](https://github.com/truthofsource/azure-hub-spoke-networking) | Separate application networks while keeping shared connections organized. |

#### Infrastructure and Delivery

| Project | Focus |
| --- | --- |
| [Application Delivery and Rollback on Azure Kubernetes Service](https://github.com/truthofsource/azure-aks-helm-release) | Verify application routing, replica settings and rollback across three Helm revisions on AKS. |
| [Building a RHEL Golden Image with Packer and Azure Compute Gallery](https://github.com/truthofsource/azure-rhel-golden-image) | Build a RHEL image with Packer and boot-test the exact Azure Compute Gallery version before promotion. |
| [Hybrid Server Management and Patch Verification](https://github.com/truthofsource/hybrid-server-management-and-patching) | Verify Arc inventory, Azure canary patch results and WSUS client enrollment across three exercises. |
| [Artifact Promotion & Verified Release](https://github.com/truthofsource/azure-artifact-promotion-and-release) | Promote the verified API/web packages without rebuilding, with a checked rollback path. |
| [Jira Service Intake and Change Management](https://github.com/truthofsource/jira-service-intake-and-change-management) | Trace staff requests through engineering handoff, Azure investigation and verified production release. |
| [Reusable Terraform Modules and Safe Infrastructure Adoption](https://github.com/truthofsource/terraform-modules-and-safe-adoption) | Reuse cloud setup patterns without accidentally replacing the resources already in use. |
| [Container Lifecycle on Azure: the CareBridge Worker](https://github.com/truthofsource/azure-container-lifecycle) | Follow a report worker from its code and Dockerfile to image checks, registry storage and deployment. |
| [Backstage Developer Portal on Azure](https://github.com/truthofsource/azure-backstage-developer-portal) | Help engineers find systems, their owners, operating instructions and release information. |

#### FinOps and Governance

| Project | Focus |
| --- | --- |
| [Azure Cost Visibility, Tagging and FinOps](https://github.com/truthofsource/azure-cost-visibility-tagging-and-finops) | Explain spending, connect resources to owners and review cost-saving changes before making them. |

#### Applications and AI

| Project | Focus |
| --- | --- |
| [Two-Tier Orders Application on Azure VMs](https://github.com/truthofsource/azure-two-tier-orders) | Verify the web-to-database network boundary and read-only PostgreSQL access on two Azure VMs. |
| [Document OCR with Python](https://github.com/truthofsource/azure-document-ocr-python) | Turn approved scanned documents into searchable text while preserving the original files. |
| [Secure RAG AI Chatbot](https://github.com/truthofsource/secure-rag-ai-chatbot) | Help staff find trusted information and get cited AI answers from documents they are allowed to read. |
| [Azure AI Inventory Tracker](https://github.com/truthofsource/azure-ai-inventory-tracker) | Track sales and shipments, prevent duplicate stock deductions, and draft restock recommendations with Azure OpenAI. |
| [AI-Assisted Employee Badge Generation (Python)](https://github.com/truthofsource/employee-badge-generation-python) | Turn authorized employee photos into consistent, print-ready badges with AI-assisted portrait preparation. |
| [Deploying React with Azure Static Web Apps](https://github.com/truthofsource/azure-react-static-web-apps) | Build the website once, then give each environment its own connection settings. |

#### Integration and Automation

| Project | Focus |
| --- | --- |
| [Dropbox to Azure Document Intake](https://github.com/truthofsource/dropbox-to-azure-document-intake) | Design an ETL pipeline that loads Dropbox files into private Azure storage, checks them for malware, and extracts text for authorized staff. |
| [Email Document Ingestion with Azure Logic Apps (Python)](https://github.com/truthofsource/azure-document-ingestion-python) | Automatically file selected email attachments and record where they came from. |
| [Fowler Background Report Retrieval](https://github.com/truthofsource/fowler-background-report-retrieval) | Find the exact existing report, preserve its PDFs and recover interrupted saves with protected evidence access. |
| [Gmail API Access and Provider MFA Recovery](https://github.com/truthofsource/gmail-api-access-and-mfa-recovery) | Help restore a business connection using the right email verification code. |

#### Data Pipelines and Analytics

| Project | Focus |
| --- | --- |
| [Azure Databricks Medallion Data Lake](https://github.com/truthofsource/azure-databricks-medallion-data-lake) | Use Azure Data Factory and Databricks to group duplicate document revisions and produce reporting tables with PySpark and Delta Lake. |

#### Monitoring and Detection

| Project | Focus |
| --- | --- |
| [Sentinel Detection & Incident Response](https://github.com/truthofsource/azure-sentinel-detection-and-incident-response) | Collect application security logs, investigate detections and exercise incident response. |

#### Security Testing and Malware Protection

| Project | Focus |
| --- | --- |
| [Windows 11 STIG Hardening with PowerShell and Tenable](https://github.com/truthofsource/azure-windows-11-stig-hardening) | Verify eleven Windows 11 STIG controls through manual changes, rollback, PowerShell remediation and Tenable audits. |
| [RHEL 9 STIG Hardening with Tenable and Bash](https://github.com/truthofsource/rhel9-stig-hardening) | Verify eleven Linux security controls through manual remediation, rollback and repeatable Bash fixes. |
| [Azure DevSecOps CI/CD Security Scanning with Trivy, Checkov, TruffleHog and OWASP ZAP](https://github.com/truthofsource/azure-devsecops-security-scanning) | Check for leaked passwords, unsafe cloud settings, insecure software and website access problems. |
| [Azure Malware Scanning & File Quarantine](https://github.com/truthofsource/secure-serverless-document-processing) | Keep uploaded files unavailable until the correct file version passes its malware check. |
| [AI-Assisted Terraform Remediation](https://github.com/truthofsource/azure-ai-assisted-terraform-remediation) | Review storage findings and verify a human-approved saved plan. |

#### Storage, Data Protection and Recovery

| Project | Focus |
| --- | --- |
| [PostgreSQL to Azure SQL: Migrating and Verifying Orders Data](https://github.com/truthofsource/azure-sql-orders-modernization) | Database modernization from PostgreSQL to Azure SQL with data verification and read-only application access after cutover. |
| [VMware ESXi to Azure Migration and Recovery](https://github.com/truthofsource/esxi-to-azure-migration-and-recovery) | Trace an ESXi migration through cutover reconciliation, isolated restore and Azure Backup verification. |
| [Azure Key Vault Encryption Wrapper](https://github.com/truthofsource/azure-envelope-encryption) | Protect sensitive fields even if someone obtains a copy of the stored records. |
| [Azure Backup & Recovery Engineering](https://github.com/truthofsource/azure-backup-and-recovery) | Recover the records, files, keys and settings the application needs to work. |
| [Azure SQL Backup & Point-in-Time Recovery](https://github.com/truthofsource/azure-sql-backup-and-recovery) | Prepare to restore the database without putting the current records at risk. |

### AWS projects

#### Identity and security

| Project | Focus |
| --- | --- |
| [AWS Non-Human Identity (NHI) Access Reviews with SailPoint IIQ](https://github.com/truthofsource/aws-workload-access-certification) | Review AWS workload permissions in SailPoint IIQ, then verify which permissions the non-human identity (NHI) retains after an operator applies the decision in AWS. |
| [AWS Landing Zone and Role-Based Access with Control Tower and IAM Identity Center](https://github.com/truthofsource/aws-account-and-iam-foundation) | Compare human and workload permissions, then verify what changes when access is removed. |
| [Dynamic PostgreSQL Credentials on EC2 with HashiCorp Vault](https://github.com/truthofsource/aws-vault-dynamic-credentials) | Revoke a database lease and compare an open PostgreSQL session with a new login. |
| [Zero-Trust Networking on Amazon EKS with Istio and Mutual TLS](https://github.com/truthofsource/aws-eks-istio-service-authorization) | Separate encrypted connections from service permissions using two Kubernetes identities. |

#### Networking, infrastructure and governance

| Project | Focus |
| --- | --- |
| [Hybrid Hub-and-Spoke Networking with AWS Transit Gateway and Site-to-Site VPN](https://github.com/truthofsource/aws-hybrid-transit-gateway) | Trace a private HTTP request and verify spoke isolation after a route change. |
| [Reusable Terraform Modules with OPA Policy-as-Code Guardrails](https://github.com/truthofsource/aws-terraform-network-guardrails) | Use Open Policy Agent (OPA) and Rego to reject Terraform plans with missing tags or public SSH access. |
| [AWS FinOps with Cost Explorer, Terraform Tag Checks and EBS Cleanup](https://github.com/truthofsource/aws-finops-reporting-safe-cleanup) | Reconcile estimated charges and identify which unattached EBS volumes are safe to retire. |

#### Containers and delivery

| Project | Focus |
| --- | --- |
| [Building a RHEL 9 Golden AMI with EC2 Image Builder](https://github.com/truthofsource/aws-rhel-golden-ami) | Build and test a RHEL 9 AMI with EC2 Image Builder and verify its backing snapshot. |
| [GitOps on Amazon EKS with Argo CD, Pod Identity and S3](https://github.com/truthofsource/aws-eks-gitops-workload-identity) | Revert a deployment in Git and check pod access to S3 separately from human access to EKS. |
| [Blue-Green and Canary Releases on EKS with Argo Rollouts and Prometheus](https://github.com/truthofsource/aws-eks-progressive-delivery) | Compare manual promotion with canary decisions based on successful application responses. |
| [Jenkins on EC2 with S3 Artifact Delivery and Integrity Checks](https://github.com/truthofsource/aws-jenkins-artifact-troubleshooting) | Diagnose a missing Jenkins parameter, verify S3 delivery and check the instance role’s access limits. |
| [Docker Compose Troubleshooting on EC2 with Prometheus and Grafana](https://github.com/truthofsource/aws-docker-container-troubleshooting) | Diagnose listener, disk, monitoring and memory failures with independent container checks. |

#### Reliability, observability and recovery

| Project | Focus |
| --- | --- |
| [Three-Tier Web Application Architecture on AWS](https://github.com/truthofsource/aws-three-tier-web-architecture) | Trace requests through three tiers on EC2, roll back a release and verify web-tier failover. |
| [Application SLOs with OpenTelemetry, Prometheus and Grafana on AWS](https://github.com/truthofsource/aws-application-observability-slos) | Measure the four golden signals and correlate a failed API request with PostgreSQL traces and logs. |
| [AWS Service Recovery with CloudWatch, EventBridge and Systems Manager](https://github.com/truthofsource/aws-event-driven-service-repair) | Prevent duplicate restarts and verify recovery with an independent application check. |
| [AWS Cross-Region Disaster Recovery with AWS Backup, RDS and EBS](https://github.com/truthofsource/aws-cross-region-backup-recovery) | Measure PostgreSQL and EBS recovery time and identify a missing acknowledged write. |
| [Active-Active APIs with AWS Lambda and DynamoDB Global Tables](https://github.com/truthofsource/aws-multi-region-active-active-architecture) | Compare regional API availability and conflicting writes across two DynamoDB replicas. |

### Hybrid identity projects

#### Workforce and workload federation

| Project | Focus |
| --- | --- |
| [Workforce Access to AWS with Microsoft Entra ID](https://github.com/truthofsource/entra-aws-workforce-federation) | Verify employee sign-in, SCIM provisioning, AWS permissions and offboarding with Microsoft Entra ID. |
| [Azure DevOps to AWS with Workload Federation](https://github.com/truthofsource/azure-devops-aws-workload-federation) | Use an Azure DevOps service connection to assume an AWS role and verify a Terraform plan with temporary credentials. |

#### Directory services and certificate management

| Project | Focus |
| --- | --- |
| [Active Directory employee lifecycle](https://github.com/truthofsource/active-directory-employee-lifecycle) | Verify onboarding, department transfers and offboarding against the same Active Directory account. |
| [Private PKI with Active Directory Certificate Services](https://github.com/truthofsource/ad-cs-private-pki) | Verify certificate issuance, revocation and offline root CA recovery with Active Directory Certificate Services. |
| [Hybrid Identity Provisioning with Microsoft Entra Cloud Sync](https://github.com/truthofsource/entra-hybrid-cloud-sync) | Validate scoped provisioning, troubleshoot failed exports and verify offboarding across AD and Microsoft Entra ID. |

#### SailPoint projects

| Project | Focus |
| --- | --- |
| [SailPoint IdentityIQ Access Governance](https://github.com/truthofsource/sailpoint-identityiq-access-governance) | Detect conflicting invoice roles and verify the reviewer’s decision in Active Directory. |
| [AWS Non-Human Identity (NHI) Access Reviews with SailPoint IIQ](https://github.com/truthofsource/aws-workload-access-certification) | Review AWS workload permissions in SailPoint IIQ, then verify which permissions the non-human identity (NHI) retains after an operator applies the decision in AWS. |

#### CyberArk projects

| Project | Focus |
| --- | --- |
| [CyberArk Privileged Access and Recovery](https://github.com/truthofsource/cyberark-privileged-access-and-recovery) | Exercise Safe permissions and verify evidence from an isolated Vault restore. |

### On-premises infrastructure

#### On-premises storage and recovery

| Project | Focus |
| --- | --- |
| [TrueNAS Storage and Verified File Recovery on Proxmox](https://github.com/truthofsource/truenas-storage-and-recovery) | Verify a single-file restore from ZFS and independently retrieve a TrueNAS configuration backup from B2. |

## Tech stack

**Azure**

<p>
  <img alt="Microsoft Azure" src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square" />
  <img alt="Azure Private Link" src="https://img.shields.io/badge/Azure_Private_Link-006E8A?style=flat-square" />
  <img alt="Azure Private DNS" src="https://img.shields.io/badge/Azure_Private_DNS-006E8A?style=flat-square" />
  <img alt="Azure Key Vault" src="https://img.shields.io/badge/Azure_Key_Vault-176B42?style=flat-square" />
  <img alt="Defender for Cloud" src="https://img.shields.io/badge/Defender_for_Cloud-176B42?style=flat-square" />
</p>

**AWS**

<p>
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" />
  <img alt="IAM Identity Center" src="https://img.shields.io/badge/IAM_Identity_Center-65348B?style=flat-square" />
  <img alt="Transit Gateway" src="https://img.shields.io/badge/Transit_Gateway-633693?style=flat-square" />
  <img alt="Amazon EKS" src="https://img.shields.io/badge/Amazon_EKS-326CE5?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" />
  <img alt="CloudWatch" src="https://img.shields.io/badge/CloudWatch-934372?style=flat-square" />
  <img alt="AWS Backup" src="https://img.shields.io/badge/AWS_Backup-256D46?style=flat-square" />
</p>

**Identity and access**

<p>
  <img alt="Microsoft Entra ID" src="https://img.shields.io/badge/Microsoft_Entra_ID-005BA1?style=flat-square" />
  <img alt="SailPoint IdentityIQ" src="https://img.shields.io/badge/SailPoint_IdentityIQ-005C76?style=flat-square" />
  <img alt="CyberArk" src="https://img.shields.io/badge/CyberArk-164B76?style=flat-square" />
  <img alt="HashiCorp Vault" src="https://img.shields.io/badge/HashiCorp_Vault-333333?style=flat-square&amp;logo=vault&amp;logoColor=white" />
</p>

**Infrastructure and delivery**

<p>
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&amp;logo=terraform&amp;logoColor=white" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-1866AA?style=flat-square&amp;logo=githubactions&amp;logoColor=white" />
  <img alt="Azure DevOps" src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square" />
  <img alt="Jira" src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&amp;logo=jira&amp;logoColor=white" />
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-99382F?style=flat-square&amp;logo=jenkins&amp;logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-126691?style=flat-square&amp;logo=docker&amp;logoColor=white" />
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" />
  <img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-A14128?style=flat-square&amp;logo=argo&amp;logoColor=white" />
  <img alt="Istio" src="https://img.shields.io/badge/Istio-4053A3?style=flat-square&amp;logo=istio&amp;logoColor=white" />
</p>

**Monitoring and security**

<p>
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-A63824?style=flat-square&amp;logo=prometheus&amp;logoColor=white" />
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-924513?style=flat-square&amp;logo=grafana&amp;logoColor=white" />
  <img alt="Microsoft Sentinel" src="https://img.shields.io/badge/Microsoft_Sentinel-005A9E?style=flat-square" />
  <img alt="Tenable Nessus" src="https://img.shields.io/badge/Tenable_Nessus-174A70?style=flat-square&amp;logo=tenable&amp;logoColor=white" />
</p>

**Languages and systems**

<p>
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-417E38?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" />
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-235A97?style=flat-square" />
  <img alt="Linux" src="https://img.shields.io/badge/Linux-333333?style=flat-square&amp;logo=linux&amp;logoColor=white" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-00618A?style=flat-square" />
</p>

| Area | Tools and practices |
| --- | --- |
| Identity & access | Entra ID, Microsoft Graph, MSAL, OAuth 2.0, OIDC, SSO, application roles, RBAC, joiner/mover/leaver automation |
| Cloud networking | Hub-and-spoke VNets, VNet peering, subnet segmentation, NSGs, Private Link, Azure Private DNS, service endpoints, DNS/TLS troubleshooting |
| Workload security | Managed identities, OIDC federation, scoped Azure permissions, Azure Key Vault, HashiCorp Vault, encryption and audit logging |
| Cloud & applications | Azure Functions, Azure SQL, Blob/Queue Storage, Logic Apps, Event Grid, React/TypeScript, Node.js, REST APIs |
| Delivery & security testing | GitHub Actions, Terraform, Docker, ACR, Trivy, Checkov, TruffleHog, OWASP ZAP, SBOMs, verified artifact promotion and rollback |
| Data protection & security monitoring | Envelope encryption, AES-256-GCM, RSA-OAEP-256 key wrapping, Defender for Storage, Defender for Cloud posture reviews, storage/Key Vault audit logs |
| Operations & recovery | Application Insights, Log Analytics, KQL, PowerShell, Python, Azure CLI, Linux, backup/restore testing and runbooks |
| AWS identity and networking | IAM Identity Center, STS, Control Tower, Transit Gateway, Site-to-Site VPN, VPC Flow Logs |
| AWS applications and data | EC2, EKS Pod Identity, API Gateway, Lambda, S3, DynamoDB global tables, RDS PostgreSQL |
| Platform delivery and reliability | Jenkins, Docker Compose, Argo CD, Argo Rollouts, Istio, Open Policy Agent, Prometheus, Grafana |
| AWS operations and recovery | CloudWatch, EventBridge, Systems Manager, AWS Backup, Cost Explorer |
| Hybrid identity | Active Directory, SailPoint IdentityIQ, CyberArk Digital Vault and Privileged Session Manager |

## Networking and security

- **Network segmentation:** Designed hub-and-spoke connectivity, VNet peering and separate workload subnets, with NSGs controlling permitted traffic.
- **Private service access:** Configured private endpoints and Azure Private DNS for selected SQL and storage paths. Troubleshot name resolution, routing, TLS and service permissions as separate parts of the connection.
- **Keyless access:** Used managed identities and scoped roles for application access to Azure services, plus GitHub Actions OIDC federation for deployments without stored cloud passwords.
- **Encryption and key custody:** Built envelope encryption with AES-256-GCM and Key Vault-backed RSA-OAEP-256 key wrapping for sensitive employee and payroll fields, with retained key versions supporting historical records.
- **Malware-controlled uploads:** Connected Defender for Storage scan results to Event Grid, queues and a dedicated processor. Restricted previews and downloads until the result matched the stored file and its authorized record.
- **Posture review and investigations:** Reviewed Defender for Cloud recommendations and resource configuration. Used Application Insights, Log Analytics, KQL and storage/Key Vault audit logs to investigate authentication, access and processing failures.

## Engineering highlights

- **Identity lifecycle and application access:** Automated employee account provisioning with Microsoft Graph and integrated Entra ID sign-in with server-side token, role and record-ownership checks.
- **Secure cloud delivery:** Used GitHub Actions OIDC federation, scoped cloud permissions and reusable Terraform modules. Added vulnerability and secret scanning, verified artifact promotion and rehearsed rollback.
- **Protected employee records:** Implemented encrypted sensitive fields, private document handling, malware-scan gates and electronic W-4 signing with protected PDFs and separate applicant/staff access.
- **Business operations automation:** Built timesheet and shift-note review, attendance notifications, provider report imports and recovery paths. Added Shift Notes in response to a state survey finding about incomplete documentation.
- **AI-assisted employee badges:** Built portrait preparation, fixed-template badge rendering, printing, issuance, reprints, revocation and protected employee downloads.
- **Engineering knowledge and recovery:** Created an Entra-protected Backstage portal with TechDocs, scoped GitHub Apps, backup procedures and an on-demand VM operating model.

## Certifications

| Certification | Issuer |
| --- | --- |
| Identity and Access Administrator Associate — **SC-300** | Microsoft |
| Azure Security Engineer Associate — **AZ-500** | Microsoft |
| Solutions Architect — Associate | AWS |
| CloudOps Engineer — Associate | AWS |
| Terraform Associate | HashiCorp |
| Security+ | CompTIA |
| CCNA | Cisco |


## Connect

[LinkedIn](https://www.linkedin.com/in/kingsley-oku-783a113b5/) · [GitHub](https://github.com/truthofsource) · [kingsleycoku@gmail.com](mailto:kingsleycoku@gmail.com)
