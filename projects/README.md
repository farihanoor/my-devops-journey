# Projects

Hands-on projects I built while learning DevOps, from small automation scripts to a full DevSecOps pipeline. Each project links to its code, notes and screenshots.

**Status:** ⬜ Planned · 🟡 In progress · ✅ Done

## Capstone: DevSecOps CI/CD pipeline
**Repo:** devops-cicd-project *(link added when the repo is created)*

A pipeline that takes a code change all the way to a running, monitored app on Kubernetes, with security checks at every step.

| Step | What it does | Tools | Status |
|---|---|---|---|
| App | A small web app in its own repo | Python, Flask | ⬜ |
| Container | Multi-stage Docker build | Docker | ⬜ |
| CI | Builds, tests and tags the image on every push | GitHub Actions, Docker Hub | ⬜ |
| Code quality | Static code analysis with a quality gate | SonarCloud | ⬜ |
| Image security | Fails the pipeline on critical vulnerabilities | Trivy | ⬜ |
| Supply chain | SBOM of every library, scanned for vulnerable dependencies | Syft, Grype | ⬜ |
| Policy | Nothing merges to main unless every check passes | GitHub branch protection | ⬜ |
| Deploy | Kubernetes manifests deployed automatically with GitOps | Kubernetes, Argo CD | ⬜ |
| Monitor | App metrics and dashboards | Prometheus, Grafana | ⬜ |
| Infrastructure | Creates the server with code (stretch goal) | Terraform, AWS | ⬜ |

## Hands-on projects

| # | Project | What I built | Tools | Week | Status |
|---|---|---|---|---|---|
| 1 | AWS resource tracker | Shell script that reports EC2, S3 and IAM resources | Bash, AWS CLI | 2 | ⬜ |
| 2 | AWS automation | Python scripts that list and manage EC2 and S3 | Python, boto3 | 3 | ⬜ |
| 3 | GitHub to Jira automation | Flask app that creates a Jira ticket from a GitHub comment | Python, Flask, Jira API | 3 | ⬜ |
| 4 | First app on AWS | Deployed an app on EC2 and exposed it securely | EC2, security groups | 3 | ⬜ |
| 5 | Server configuration | Playbook that installs and starts nginx on several servers | Ansible, EC2 | 3 | ⬜ |
| 6 | Kubernetes on AWS | Built a real cluster, deployed and exposed an app | KOPS, Kubernetes, EC2, S3 | 4 | ⬜ |
| 7 | Containerized Django app | Packaged a Django app with a multi-stage build | Docker | 4 | ⬜ |
| 8 | Kubernetes monitoring | Dashboards, custom metrics and email alerts | Prometheus, Grafana, Helm | 5 | ⬜ |
| 9 | Jenkins CI pipeline | Pipeline that builds an image and pushes it to Docker Hub | Jenkins, Docker | 6 | ⬜ |
| 10 | CI/CD on AWS | Build and deploy pipeline using AWS services | CodeBuild, CodePipeline, CodeDeploy | 7 | ⬜ |
| 11 | Cost optimization | Lambda function that finds unused EBS snapshots | AWS Lambda, Python | 7 | ⬜ |
| 12 | AWS infrastructure as code | Full AWS setup created and destroyed with code | Terraform, AWS | 8 | ⬜ |
| 13 | GitOps on Azure | Azure Pipelines builds images, Argo CD deploys them | Azure DevOps, Argo CD, Kubernetes | 9 | ⬜ |
| 14 | E-commerce app on AKS | Multi-service app deployed on managed Kubernetes | Azure Kubernetes Service | 9 | ⬜ |
| 15 | AIOps log analysis | Python tool that uses AI to analyse application logs | Python, AI | 10 | ⬜ |

## Next projects
Five advanced projects I plan to build next, and where each one fits in my plan.

| # | Project | What it does | Plan | Status |
|---|---|---|---|---|
| 1 | Production-ready AI agent | Deploys an agent on Kubernetes with private networking, its own identity, RBAC and monitoring | Part of the AI SRE agent project (its final week) | ⬜ |
| 2 | DevSecOps pipeline | Unit tests, code analysis, image scanning, SBOM and policy checks in CI/CD | Built into my capstone above | ⬜ |
| 3 | AI SRE agent | Turns a Prometheus alert into a Slack incident channel and a Jira ticket, adds the right people and docs, and posts an AI root cause summary | February to March 2027 | ⬜ |
| 4 | AI cost optimization | Collects Kubernetes usage data and uses an LLM to suggest right-sizing and scaling schedules | March to April 2027 | ⬜ |
| 5 | AI-powered developer platform | Deploys an app to Kubernetes from its source code with one request: builds the image, generates the manifests, uses Terraform when needed | April to May 2027 | ⬜ |

## How each project is documented
Every finished project has its own page with:
* **The problem:** what it solves
* **What I built:** a short description and a diagram
* **How to run it:** the commands
* **Screenshots:** proof it works (saved in `assets/`)
* **What I learned:** including what went wrong and how I fixed it