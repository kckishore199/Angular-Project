# Angular-Project

Absolutely. Your project can be designed as a real-world Azure DevOps + GitHub + Terraform + AKS + ACR + Argo CD + On-Prem Oracle implementation.

One important correction first: Argo CD should not be thought of as “installed in one pod.” Argo CD is installed into an argocd namespace and normally consists of multiple Kubernetes components/pods. For a lab project you can use the standard non-HA installation; for production, use an HA setup.

1. Final architecture
5

I recommend this flow:

                    DEVELOPER
                        |
                        | git push / PR
                        v
                +----------------+
                |    GitHub      |
                | Angular Source |
                +-------+--------+
                        |
                        | Webhook / CI Trigger
                        v
              +---------------------+
              |   Azure DevOps      |
              |   YAML Pipeline     |
              +----------+----------+
                         |
             +-----------+-----------+
             |                       |
             v                       v
       npm install/build       npm test/lint
             |                       |
             +-----------+-----------+
                         |
                         v
                   Docker Build
                         |
                         v
                +------------------+
                |      ACR         |
                | Angular Image    |
                +--------+---------+
                         |
                         | image: v1.0.25
                         |
             Azure DevOps updates
             GitOps repository
                         |
                         v
                +------------------+
                | GitHub GitOps     |
                | K8s manifests     |
                | image tag         |
                +--------+---------+
                         ^
                         |
                    watches Git
                         |
                +--------+---------+
                |     Argo CD      |
                |  inside AKS      |
                +--------+---------+
                         |
                         | Sync
                         v
                +------------------+
                |       AKS        |
                | Angular Pods      |
                | Service/Ingress  |
                +--------+---------+
                         |
                         | HTTPS
                         v
                    Angular UI
                         |
                         | API calls
                         v
                 +---------------+
                 | Backend API   |
                 | .NET/Node.js  |
                 +-------+-------+
                         |
                         | Oracle TCP 1521
                         |
              VPN / ExpressRoute
                         |
                         v
              +-------------------+
              | ON-PREMISES      |
              | Oracle Database  |
              +-------------------+

This follows the GitOps model where Argo CD watches a Git repository and reconciles the desired Kubernetes state into AKS. Microsoft documents this pattern for AKS + Argo CD.

2. Technologies used
Layer	Technology
Source code	GitHub
Frontend	Angular
CI	Azure DevOps YAML
Build	Node.js / npm
Testing	Angular/Jasmine/Karma or Jest
Container	Docker
Registry	Azure Container Registry
Kubernetes	Azure Kubernetes Service
CD/GitOps	Argo CD
IaC	Terraform
Cloud	Microsoft Azure
Database	On-Prem Oracle
Connectivity	VPN Gateway / ExpressRoute
Secrets	Azure Key Vault
Monitoring	Azure Monitor / Log Analytics
Ingress	NGINX Ingress or Application Gateway
Security	Entra ID, Managed Identity, RBAC
GitOps	GitHub Kubernetes repository

Azure's recommended AKS CI/CD architecture similarly separates source, build/test, container publishing and AKS deployment.

3. Recommended GitHub repository structure

I recommend 3 repositories rather than putting everything into one repository.

Repository 1 — Angular application
angular-application/
│
├── src/
├── public/
├── angular.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── Dockerfile
├── nginx.conf
├── azure-pipelines.yml
└── README.md
Repository 2 — Kubernetes GitOps
angular-gitops/
│
├── environments/
│   │
│   ├── dev/
│   │   ├── namespace.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   └── configmap.yaml
│   │
│   ├── qa/
│   │   └── ...
│   │
│   └── prod/
│       └── ...
│
├── argocd/
│   └── application.yaml
│
└── README.md
Repository 3 — Infrastructure
azure-infrastructure/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tfvars
│
└── modules/
    │
    ├── resource-group/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── acr/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── aks/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── key-vault/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── monitoring/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf

This matches Terraform's recommended module approach: reusable modules contain resources, variables and outputs, while the root module composes them.

4. Phase 1 — Create Angular application

Create an Angular project:

npm install -g @angular/cli

ng new angular-devops-app

cd angular-devops-app

npm install

ng serve

Open:

http://localhost:4200

Create something meaningful rather than just "Hello World."

For example:

Angular Employee Portal
│
├── Login
├── Dashboard
├── Employee List
├── Employee Details
└── Reports

For your interview project, I recommend:

Angular UI
     |
     v
REST API
     |
     v
Oracle Database
5. Important Oracle architecture point

An Angular application should not directly connect to Oracle.

Do NOT do:

Browser
   |
Angular
   |
Oracle DB

Instead:

Browser
   |
   | HTTPS
   v
Angular
   |
   | HTTPS REST API
   v
Backend API
   |
   | Oracle connection
   | TCP 1521
   v
On-Prem Oracle

This is much more realistic and gives you a stronger DevOps project.

You could use:

Angular
   |
.NET Web API
   |
Oracle

or:

Angular
   |
Node.js API
   |
Oracle

For your DevOps profile, I'd recommend:

Angular + .NET Web API + Oracle.

6. Phase 2 — Create Dockerfile

For Angular, use a multi-stage Docker build.

FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist/angular-devops-app/browser /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

Depending on your Angular version/build output, verify the actual directory under:

dist/
7. nginx.conf

Angular needs SPA routing support.

server {

    listen 80;

    server_name _;

    root /usr/share/nginx/html;

    index index.html;

    location / {

        try_files $uri $uri/ /index.html;

    }

    location /health {

        access_log off;

        return 200 'healthy';

        add_header Content-Type text/plain;

    }
}

Now test locally:

docker build -t angular-app:1.0 .

docker run -p 8080:80 angular-app:1.0

Open:

http://localhost:8080
8. Phase 3 — Create Azure resources with Terraform

Your Terraform architecture should be:

Terraform
   |
   +---- Resource Group
   |
   +---- VNet
   |       |
   |       +---- AKS Subnet
   |       |
   |       +---- Gateway/API Subnet
   |
   +---- ACR
   |
   +---- AKS
   |
   +---- Key Vault
   |
   +---- Log Analytics
   |
   +---- Monitoring
   |
   +---- VPN Gateway

For current Terraform AzureRM work, use the current AzureRM provider rather than copying old AKS examples blindly; the provider documentation currently lists the 4.x line and recommends using the latest provider for AKS.

9. Terraform provider

providers.tf

terraform {
  required_version = ">= 1.6.0"

  required_providers {

    azurerm = {

      source  = "hashicorp/azurerm"

      version = "~> 4.0"

    }
  }
}

provider "azurerm" {

  features {}

}
10. Root main.tf
module "resource_group" {

  source = "./modules/resource-group"

  name     = var.resource_group_name
  location = var.location

}


module "network" {

  source = "./modules/network"

  resource_group_name = module.resource_group.name
  location            = var.location

  vnet_name = var.vnet_name

}


module "acr" {

  source = "./modules/acr"

  resource_group_name = module.resource_group.name
  location            = var.location

  acr_name = var.acr_name

}


module "aks" {

  source = "./modules/aks"

  resource_group_name = module.resource_group.name
  location            = var.location

  aks_name = var.aks_name

  subnet_id = module.network.aks_subnet_id

  acr_id = module.acr.id

}
11. variables.tf
variable "location" {

  description = "Azure region"

  type = string

  default = "Central India"
}


variable "resource_group_name" {

  description = "Resource group name"

  type = string

  default = "rg-angular-devops"
}


variable "vnet_name" {

  description = "VNet name"

  type = string

  default = "vnet-angular-devops"
}


variable "acr_name" {

  description = "ACR name"

  type = string

}


variable "aks_name" {

  description = "AKS cluster name"

  type = string

  default = "aks-angular-devops"
}
12. Resource Group module

modules/resource-group/main.tf

resource "azurerm_resource_group" "this" {

  name     = var.name
  location = var.location

}

modules/resource-group/variables.tf

variable "name" {
  type = string
}

variable "location" {
  type = string
}

modules/resource-group/outputs.tf

output "name" {

  value = azurerm_resource_group.this.name

}

output "id" {

  value = azurerm_resource_group.this.id

}
13. Network module

Create:

VNet
 |
 +--- AKS subnet
 |
 +--- Gateway subnet
 |
 +--- Application Gateway subnet

Example:

resource "azurerm_virtual_network" "this" {

  name                = var.vnet_name
  location            = var.location
  resource_group_name = var.resource_group_name

  address_space = ["10.10.0.0/16"]

}


resource "azurerm_subnet" "aks" {

  name = "snet-aks"

  resource_group_name = var.resource_group_name

  virtual_network_name = azurerm_virtual_network.this.name

  address_prefixes = ["10.10.1.0/24"]

}
14. ACR module
resource "azurerm_container_registry" "this" {

  name                = var.acr_name

  resource_group_name = var.resource_group_name

  location = var.location

  sku = "Standard"

  admin_enabled = false

}

I recommend not using ACR admin username/password.

Instead use:

AKS Managed Identity
        |
        | AcrPull
        v
       ACR

That is a much better production design.

15. AKS module

Conceptually:

resource "azurerm_kubernetes_cluster" "this" {

  name = var.aks_name

  location = var.location

  resource_group_name = var.resource_group_name

  dns_prefix = var.aks_name


  default_node_pool {

    name = "system"

    node_count = 2

    vm_size = "Standard_D4s_v5"

    vnet_subnet_id = var.subnet_id

  }


  identity {

    type = "SystemAssigned"

  }


  network_profile {

    network_plugin = "azure"

    network_policy = "azure"

  }

}

Then grant the AKS kubelet identity permission to pull from ACR.

AKS
 |
 | Managed Identity
 |
 | AcrPull
 v
ACR

AKS supports identity-based access to ACR, and Microsoft recommends managed identity approaches rather than embedding registry credentials.

16. Terraform execution

From the Terraform directory:

terraform init

Then:

terraform fmt

Then:

terraform validate

Then:

terraform plan

Finally:

terraform apply

After successful deployment:

az aks get-credentials \
  --resource-group rg-angular-devops \
  --name aks-angular-devops

Check:

kubectl get nodes

Expected:

NAME                                STATUS
aks-system-xxxxx-vmss000000         Ready
aks-system-xxxxx-vmss000001         Ready
17. Phase 4 — Install Argo CD

Connect to AKS:

az aks get-credentials \
  --resource-group rg-angular-devops \
  --name aks-angular-devops

Create namespace:

kubectl create namespace argocd

Install:

kubectl apply \
  -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

This is the standard Argo CD installation approach.

Check:

kubectl get pods -n argocd

You'll see multiple Argo components, for example:

argocd-application-controller
argocd-applicationset-controller
argocd-dex-server
argocd-notifications-controller
argocd-redis
argocd-repo-server
argocd-server

So again:

Don't describe Argo CD as one pod in an interview.

Say:

"I installed Argo CD into the AKS cluster in the dedicated argocd namespace. Argo CD continuously monitors the GitOps repository and reconciles the desired Kubernetes state with the AKS cluster."

That's much stronger.

18. Access Argo CD

For learning:

kubectl port-forward svc/argocd-server \
  -n argocd 8080:443

Then:

https://localhost:8080

Get initial password:

kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

You can install the Argo CLI as well.

19. Phase 5 — Kubernetes manifests

Create:

angular-gitops/

environments/
└── dev/
    ├── namespace.yaml
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
20. Namespace
apiVersion: v1
kind: Namespace

metadata:

  name: angular-dev
21. Deployment

deployment.yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: angular-app

  namespace: angular-dev


spec:

  replicas: 2

  selector:

    matchLabels:

      app: angular-app


  template:

    metadata:

      labels:

        app: angular-app


    spec:

      containers:

      - name: angular-app

        image: myacr.azurecr.io/angular-app:1.0.0

        ports:

        - containerPort: 80


        resources:

          requests:

            cpu: "100m"

            memory: "128Mi"

          limits:

            cpu: "500m"

            memory: "512Mi"


        readinessProbe:

          httpGet:

            path: /health

            port: 80

          initialDelaySeconds: 5

          periodSeconds: 10


        livenessProbe:

          httpGet:

            path: /health

            port: 80

          initialDelaySeconds: 15

          periodSeconds: 20
22. Service
apiVersion: v1

kind: Service

metadata:

  name: angular-service

  namespace: angular-dev


spec:

  selector:

    app: angular-app


  ports:

  - port: 80

    targetPort: 80


  type: ClusterIP
23. Ingress

If you're using NGINX:

apiVersion: networking.k8s.io/v1

kind: Ingress

metadata:

  name: angular-ingress

  namespace: angular-dev

  annotations:

    nginx.ingress.kubernetes.io/ssl-redirect: "true"


spec:

  ingressClassName: nginx

  rules:

  - host: angular-dev.example.com

    http:

      paths:

      - path: /

        pathType: Prefix

        backend:

          service:

            name: angular-service

            port:

              number: 80

Architecture:

Internet
   |
   v
Ingress / Load Balancer
   |
   v
Angular Service
   |
   +--------+
   |        |
   v        v
Pod      Pod
24. Phase 6 — Create Argo Application

argocd/application.yaml

apiVersion: argoproj.io/v1alpha1

kind: Application

metadata:

  name: angular-dev

  namespace: argocd


spec:

  project: default


  source:

    repoURL: https://github.com/YOUR-USER/angular-gitops.git

    targetRevision: main

    path: environments/dev


  destination:

    server: https://kubernetes.default.svc

    namespace: angular-dev


  syncPolicy:

    automated:

      prune: true

      selfHeal: true

    syncOptions:

    - CreateNamespace=true

Apply:

kubectl apply -f argocd/application.yaml

Check:

kubectl get applications -n argocd

Argo CD can create an application from a Git repository and synchronize it into Kubernetes; that Git-to-cluster pull/reconciliation behavior is the key part of GitOps.

25. Phase 7 — Azure DevOps connection to GitHub

Azure Pipelines can directly use GitHub repositories for CI. Microsoft recommends the GitHub App authentication method for CI pipelines.

Go to:

Azure DevOps
   |
   +-- Project
       |
       +-- Project Settings
           |
           +-- Service Connections

Create:

GitHub Service Connection

Prefer:

GitHub App

rather than manually storing a PAT where possible.

26. Create Azure service connection

In Azure DevOps:

Project Settings
   |
   +-- Service Connections
       |
       +-- New Service Connection
           |
           +-- Azure Resource Manager

Name:

sc-azure-dev

Your pipeline will use it for Azure operations.

Azure DevOps service connections provide authenticated access to external resources and can be referenced from YAML pipelines.

27. Create ACR service connection

You can create:

Docker Registry

or use Azure authentication through an Azure service connection and Docker tasks.

Example name:

sc-acr
28. CI pipeline

Your pipeline should do:

GitHub
   |
   | Push
   v
Azure DevOps
   |
   +---- npm install
   |
   +---- npm lint
   |
   +---- npm test
   |
   +---- npm build
   |
   +---- Docker build
   |
   +---- Trivy scan
   |
   +---- Docker push
   |
   v
ACR

This is CI.

29. Azure DevOps YAML

azure-pipelines.yml

trigger:

- main


pool:

  vmImage: ubuntu-latest


variables:

  nodeVersion: '22.x'

  imageRepository: 'angular-app'

  containerRegistry: 'myacr.azurecr.io'

  imageTag: '$(Build.BuildId)'


stages:

- stage: Build

  displayName: Build and Test


  jobs:

  - job: Build

    steps:


    - task: NodeTool@0

      inputs:

        versionSpec: '$(nodeVersion)'

      displayName: Install Node.js


    - script: |

        npm ci

      displayName: Install dependencies


    - script: |

        npm run lint

      displayName: Run lint


    - script: |

        npm test -- --watch=false --browsers=ChromeHeadless

      displayName: Run unit tests


    - script: |

        npm run build

      displayName: Build Angular


    - task: Docker@2

      displayName: Build and Push Docker Image

      inputs:

        command: buildAndPush

        repository: $(imageRepository)

        dockerfile: Dockerfile

        containerRegistry: sc-acr

        tags: |

          $(imageTag)


    - script: |

        echo "Image: $(containerRegistry)/$(imageRepository):$(imageTag)"

      displayName: Display Image

Azure Pipelines supports GitHub as the source repository and can trigger builds from commits/PRs.

30. Add security scanning

For a stronger project:

Angular Code
     |
     +-- npm audit
     |
     +-- SonarQube
     |
     +-- Trivy filesystem scan
     |
     +-- Docker build
     |
     +-- Trivy image scan
     |
     v
    ACR

Example:

trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  myacr.azurecr.io/angular-app:$(Build.BuildId)

This makes your project DevSecOps, not just CI/CD.

31. The most important part — updating GitOps

After pushing:

myacr.azurecr.io/angular-app:125

you need Argo CD to know:

image: myacr.azurecr.io/angular-app:125

The clean GitOps flow is:

ADO CI
 |
 +-- Build
 +-- Test
 +-- Docker
 +-- Push ACR
 |
 +-- Update GitOps repo
          |
          v
     GitHub GitOps
          |
          v
       Argo CD
          |
          v
         AKS

Microsoft's GitOps architecture similarly uses a Git repository as the desired state and Argo CD to pull/reconcile that state into AKS.

32. Update image tag

For a simple lab implementation, Azure Pipeline can update:

environments/dev/deployment.yaml

from:

image: myacr.azurecr.io/angular-app:100

to:

image: myacr.azurecr.io/angular-app:101

Then:

git add .
git commit
git push

Argo sees:

Git changed
     |
     v
Argo detects change
     |
     v
Argo sync
     |
     v
AKS rolling deployment
Better production approach

For a serious production design, I'd use Helm or Kustomize rather than directly modifying raw Deployment YAML.

For example:

angular-gitops/

charts/
└── angular-app/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml

Then only update:

image:
  repository: myacr.azurecr.io/angular-app
  tag: "125"
33. Final CI/CD flow

This is the flow I recommend you demonstrate:

4
                 ┌─────────────────┐
                 │     GitHub      │
                 │ Angular Source  │
                 └────────┬────────┘
                          │
                          │ Push
                          ▼
                 ┌─────────────────┐
                 │ Azure DevOps    │
                 │ YAML Pipeline   │
                 └────────┬────────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
              ▼           ▼           ▼
           npm ci       npm test     npm build
              │           │           │
              └───────────┼───────────┘
                          │
                          ▼
                    Docker Build
                          │
                          ▼
                    Security Scan
                          │
                          ▼
                 ┌─────────────────┐
                 │      ACR        │
                 │ angular-app:125 │
                 └────────┬────────┘
                          │
                          │ update tag
                          ▼
                 ┌─────────────────┐
                 │ GitHub GitOps   │
                 │ deployment.yaml │
                 └────────┬────────┘
                          │
                          │ Git Pull
                          ▼
                 ┌─────────────────┐
                 │    Argo CD      │
                 │     in AKS      │
                 └────────┬────────┘
                          │
                          │ Sync
                          ▼
              ┌───────────────────────┐
              │          AKS          │
              │                       │
              │  Angular Deployment   │
              │      ↓       ↓        │
              │    Pod       Pod      │
              │                       │
              │     Ingress           │
              └───────────┬───────────┘
                          │
                          ▼
                     Angular UI
                          │
                          ▼
                     Backend API
                          │
                   VPN / ExpressRoute
                          │
                          ▼
                ┌──────────────────┐
                │ On-Prem Oracle   │
                │     DB :1521     │
                └──────────────────┘
34. Oracle connectivity

This is one of the most important parts of your project.

You have:

Azure
│
├── AKS
│
└── VNet
      |
      |
      | VPN / ExpressRoute
      |
      v
On-Premises
      |
      └── Oracle DB

For example:

Azure VNet
10.10.0.0/16

       |
       | Site-to-Site VPN
       |
       v

Corporate Network
192.168.0.0/16

       |
       v

Oracle DB
192.168.10.50:1521

Your API might use:

ORACLE_HOST=192.168.10.50
ORACLE_PORT=1521
ORACLE_SERVICE=ORCL

Do not put these values directly into GitHub.

Use:

Azure Key Vault
       |
       v
AKS workload
       |
       v
Backend API
       |
       v
Oracle
35. Security architecture

For a strong real-world implementation:

                         Azure
                           |
                    ┌──────┴───────┐
                    |              |
                   ACR          Key Vault
                    |              |
                    |              |
                    v              v
                   AKS <------ Managed Identity
                    |
          ┌─────────┴─────────┐
          |                   |
       Angular              API
          |                   |
          |                   |
          └─────────┬─────────┘
                    |
                    |
               Private Network
                    |
                 VPN/ER
                    |
                    v
                 Oracle

Use:

Managed Identity
RBAC
ACR AcrPull
Key Vault
Kubernetes Secrets only where appropriate
Network Security Groups
Private endpoints where applicable
TLS/HTTPS
Network policies
Container image scanning
Non-root containers
Resource requests/limits
36. Terraform CI/CD pipeline

Don't manually run:

terraform apply

forever.

Create another Azure DevOps pipeline:

GitHub Terraform Repo
        |
        v
Azure DevOps
        |
        +--- terraform fmt
        |
        +--- terraform validate
        |
        +--- terraform plan
        |
        +--- Manual Approval
        |
        +--- terraform apply
        |
        v
Azure

Example:

trigger:

- main


pool:

  vmImage: ubuntu-latest


stages:

- stage: Validate

  jobs:

  - job: Terraform

    steps:

    - task: TerraformInstaller@1

      inputs:

        terraformVersion: latest


    - script: terraform init

    - script: terraform fmt -check

    - script: terraform validate

    - script: terraform plan

Then have a separate:

Apply

stage protected by an Azure DevOps Environment approval.

37. Terraform remote state

Don't keep:

terraform.tfstate

only on your laptop.

Use:

Azure Storage Account
        |
        v
Terraform State

Architecture:

Azure DevOps
      |
      | terraform init
      v
Storage Account
      |
      └── tfstate

Example backend concept:

terraform {
  backend "azurerm" {

    resource_group_name  = "rg-tfstate"

    storage_account_name = "stterraformxxxx"

    container_name       = "tfstate"

    key                 = "angular-devops.tfstate"

  }
}

Protect the state carefully because Terraform state can contain sensitive infrastructure data.

38. Monitoring

Add:

AKS
 |
 +---- Azure Monitor
 |
 +---- Log Analytics
 |
 +---- Container Insights
 |
 +---- Prometheus
 |
 +---- Grafana

Monitor:

CPU
Memory
Pod restarts
Pod availability
HTTP errors
Ingress traffic
Node health
Application logs
Deployment failures

Create alerts:

Pod restart > threshold
        |
        v
Azure Monitor Alert
        |
        v
Email / Teams
39. What happens when developer pushes code?

This is the exact scenario you should demonstrate.

Step 1

Developer changes Angular:

<h1>Employee Dashboard</h1>
Step 2

Developer:

git add .
git commit -m "Updated dashboard"
git push origin main
Step 3

GitHub triggers Azure DevOps.

GitHub
  ↓
Azure DevOps

Azure Pipelines supports GitHub push/PR integration.

Step 4

Pipeline:

npm ci
   ↓
npm lint
   ↓
npm test
   ↓
npm build
Step 5

Docker:

Dockerfile
    ↓
Docker Build
Step 6

Security:

Trivy
   ↓
HIGH/CRITICAL?
   |
   +--- YES → FAIL
   |
   +--- NO
         |
         v
       Continue
Step 7

Push:

myacr.azurecr.io/angular-app:126
Step 8

GitOps repository changes:

image:
  tag: "126"
Step 9

Argo CD detects Git change.

GitHub
   ↓
Argo CD
   ↓
Compare desired state
   ↓
Sync
Step 10

Kubernetes performs rolling update:

Old Pod
   ↓
New Pod
   ↓
Health Check
   ↓
Traffic
Step 11

User opens:

https://angular-dev.company.com

and gets the new version.

40. What you should show in the final project

For your portfolio/interview, demonstrate these screens:

1. GitHub
Angular source repository
2. Azure DevOps
Pipeline
 ├── Build
 ├── Test
 ├── Docker
 ├── Security Scan
 └── Push ACR
3. ACR
Repositories

angular-app

Tags:
125
126
127
4. AKS
kubectl get nodes
kubectl get pods -n angular-dev
kubectl get svc -n angular-dev
kubectl get ingress -n angular-dev
5. Argo CD

Show:

Application: angular-dev

Sync Status: Synced
Health: Healthy
Repository: GitHub
Revision: main
6. Terraform

Show:

terraform plan
terraform apply

and Azure resources.

7. Oracle

Show:

Angular
   ↓
API
   ↓
Oracle

with the API successfully retrieving Oracle data.

41. Best project folder structure

I would ultimately build it like this:

PROJECT
│
├── angular-app/
│   │
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── azure-pipelines.yml
│
│
├── gitops/
│   │
│   ├── argocd/
│   │   └── application.yaml
│   │
│   ├── environments/
│   │   ├── dev/
│   │   │   ├── namespace.yaml
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── ingress.yaml
│   │   │
│   │   ├── qa/
│   │   └── prod/
│   │
│   └── README.md
│
│
└── infrastructure/
    │
    ├── providers.tf
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ├── terraform.tfvars
    │
    └── modules/
        │
        ├── resource-group/
        ├── network/
        ├── acr/
        ├── aks/
        ├── key-vault/
        ├── monitoring/
        └── vpn/
42. Complete project lifecycle

Your final project becomes:

                   ┌──────────────┐
                   │    GitHub    │
                   │ Angular Code │
                   └──────┬───────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Azure DevOps CI  │
                 ├─────────────────┤
                 │ npm install      │
                 │ lint             │
                 │ unit test        │
                 │ Angular build    │
                 │ Docker build     │
                 │ Trivy scan       │
                 │ Push ACR         │
                 └────────┬────────┘
                          │
                          ▼
                    ┌───────────┐
                    │    ACR    │
                    │ image:v1  │
                    └─────┬─────┘
                          │
                          ▼
                  GitOps Repository
                          │
                          ▼
                    ┌───────────┐
                    │  Argo CD  │
                    └─────┬─────┘
                          │
                          ▼
                ┌──────────────────┐
                │       AKS        │
                │                  │
                │ Angular Pods     │
                │ API Pods         │
                │ Ingress          │
                └────────┬─────────┘
                         │
                         │ VPN / ER
                         ▼
                ┌─────────────────┐
                │ On-Prem Oracle  │
                │     :1521       │
                └─────────────────┘
43. How I'd implement it in phases

Don't try to build everything at once. Do it in this order:

Phase	Work
1	Create Angular application
2	Dockerize Angular
3	Run Angular container locally
4	Create GitHub repositories
5	Create Terraform modules
6	Provision VNet + ACR + AKS
7	Connect AKS to ACR
8	Install Argo CD
9	Create Kubernetes manifests
10	Deploy Angular manually to AKS
11	Connect Argo CD → GitHub
12	Create Azure DevOps CI YAML
13	Build/test Docker image
14	Push image to ACR
15	Update GitOps image tag
16	Argo CD automatically deploys
17	Add Oracle API
18	Configure VPN/ExpressRoute
19	Connect API → Oracle
20	Add Key Vault
21	Add monitoring
22	Add security scanning
23	Add QA/Prod environments
24	Add approvals and rollback
The key interview explanation

If an interviewer asks "Explain your project", you can say:

"I implemented a GitOps-based CI/CD platform for an Angular application. Source code is maintained in GitHub and Azure DevOps YAML pipelines are integrated with GitHub for continuous integration. The pipeline performs npm dependency installation, linting, unit testing, Angular production build, Docker image creation and vulnerability scanning before pushing the image to Azure Container Registry. For continuous delivery, I use Argo CD deployed inside AKS. The pipeline updates the image version in a separate GitOps repository, and Argo CD continuously monitors that repository and reconciles the desired state into AKS. Infrastructure including the VNet, subnets, ACR, AKS, Key Vault and monitoring components is provisioned using modular Terraform. The application backend communicates with an on-premises Oracle database through private network connectivity using VPN or ExpressRoute. Secrets are managed through Azure Key Vault and workloads use managed identities and RBAC rather than static credentials."

That is a very strong Senior Azure DevOps / Kubernetes project because it demonstrates GitHub, Azure DevOps, CI/CD, Docker, ACR, AKS, Kubernetes, Argo CD, GitOps, Terraform, networking, security, monitoring and hybrid-cloud/on-prem Oracle integration.
