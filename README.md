# CI/CD Pipeline for Azure App Service
### Azure DevOps | GitHub Actions | Python Flask | Azure

A production-ready Python Flask web application with fully automated CI/CD pipelines 
implemented using both Azure DevOps and GitHub Actions, deploying to Microsoft Azure 
App Service on every code push.

---

## 🌐 Live URL
https://my-flask-app-dnahh6hpg9esfhfw.centralindia-01.azurewebsites.net


## 📸 Screenshots

### Live App
![Live App](screenshots/Live app.png)

### Azure DevOps Pipeline
![Azure DevOps](screenshots/azuredevops.png)

### GitHub Actions Pipeline
![GitHub Actions](screenshots/githubactions.png)

---

## 📌 Project Highlights
- Built and deployed a Python Flask app to Azure App Service using two different CI/CD approaches
- Configured YAML-based pipelines with separate build and deploy stages
- Automated deployment triggered on every push to the main branch — zero manual steps
- Implemented service principal authentication for secure Azure DevOps access
- Compared Azure DevOps and GitHub Actions side by side for deployment speed and configuration

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Language | Python 3.12 |
| Framework | Flask |
| Production Server | Gunicorn |
| Cloud Platform | Microsoft Azure |
| Hosting | Azure App Service (Free F1, Linux) |
| CI/CD Tool 1 | Azure DevOps Pipelines |
| CI/CD Tool 2 | GitHub Actions |
| Version Control | Git + GitHub |

---

## 📁 Project Structure
my-flask-app/

├── app.py                        # Flask app with / and /health endpoints

├── requirements.txt              # Flask + Gunicorn dependencies

├── azure-pipelines.yml           # Azure DevOps CI/CD pipeline (2 stages)

├── .github/

│   └── workflows/

│       └── deploy.yml            # GitHub Actions CI/CD pipeline

├── .gitignore

└── README.md

---

## ⚙️ Pipeline 1 — Azure DevOps

**File:** `azure-pipelines.yml`

**How it works:**
1. Triggered automatically on every push to `main` branch
2. **Build Stage:**
   - Sets up Python 3.12 environment
   - Installs dependencies from `requirements.txt`
   - Packages code into a `.zip` artifact
3. **Deploy Stage:**
   - Authenticates with Azure using Service Principal
   - Deploys the zip package to Azure App Service

**Authentication:** Azure Resource Manager Service Connection using manually 
created App Registration in Microsoft Entra ID with Contributor role assignment.

---

## ⚙️ Pipeline 2 — GitHub Actions

**File:** `.github/workflows/deploy.yml`

**How it works:**
1. Triggered automatically on every push to `main` branch
2. **Single Job (build-and-deploy):**
   - Checks out code from GitHub
   - Sets up Python 3.12
   - Installs dependencies
   - Deploys directly to Azure App Service using Publish Profile

**Authentication:** Azure Web App Publish Profile stored as GitHub repository secret.

---

## 📊 Pipeline Comparison

| Feature | Azure DevOps | GitHub Actions |
|---|---|---|
| Pipeline location | dev.azure.com | Inside GitHub repo |
| YAML file | azure-pipelines.yml | .github/workflows/deploy.yml |
| Stages | 2 (Build + Deploy) | 1 (build-and-deploy) |
| Avg. duration | ~2 minutes | ~31 seconds |
| Authentication | Service Principal | Publish Profile |
| Trigger | Push to main | Push to main |
| Free tier | 1800 mins/month | 2000 mins/month |

---

## 🚀 API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Homepage — returns HTML welcome message |
| `/health` | GET | Health check — returns `{"status": "ok"}` |

---

## 🔧 How to Run Locally

```bash
# Clone the repository
git clone https://github.com/Gulzargullu/my-flask-app.git
cd my-flask-app

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py

# Visit http://127.0.0.1:5000
```

---

## 📝 Key Learnings
- How to set up Azure App Service for Python applications
- How to write multi-stage YAML pipelines in Azure DevOps
- How to configure GitHub Actions workflows for Azure deployment
- How to create and manage Service Principals in Microsoft Entra ID
- Difference between Azure DevOps and GitHub Actions for CI/CD