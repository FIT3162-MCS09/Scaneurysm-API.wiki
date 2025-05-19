
# ⚙️ Setup Guide for `Scaneurysm-API`

Welcome to the backend setup guide for the `FIT3162_MCS09` project. This guide walks you through how to get the Django-based backend up and running locally using Docker, as well as preparing for development and deployment.

---

## 📦 Prerequisites

Before setting up the backend, ensure you have the following installed:

- [Python 3.10+](https://www.python.org/downloads/)
- [Docker](https://www.docker.com/products/docker-desktop)
- [Git](https://git-scm.com/)
- AWS account with sufficient permissions
- MySQL-compatible database or RDS instance

---

## 📁 Clone the Repository

```bash
git clone https://github.com/FIT3162-MCS09/Scaneurysm-API.git
cd Scaneurysm-API
```
⸻

🔐 Environment Configuration

Step 1: Obtain the .env file
	•	Request the .env file from a team member via WhatsApp.
	•	⚠️ Never commit this file to GitHub. It contains sensitive credentials.

Step 2: Place the .env file
	•	Save the .env file in the root directory of the project (same level as docker-compose.yml).

Example contents:

```
DB_NAME=mcs09
USER=your_database_user
PASS=your_database_password
ENDPOINT=your_db_host_or_endpoint
```

⸻

🐳 Running Locally with Docker

Step 1: Start the backend
```
docker-compose up --build
```
This will:
	•	Start the Django server
	•	Set up MySQL and link it via Docker networks
	•	Prepare SHAP/Lambda integration stubs if needed

⸻

🧪 Running Locally Without Docker (For Devs)

Step 1: Install dependencies
```
pip install -r requirements.txt
```
Step 2: Run Django migrations
```
python manage.py migrate
```
Step 3: Start the development server
```
python manage.py runserver
```

⸻

🧬 API Documentation

Once the server is running, visit:
```
http://localhost:8000/api/docs
```
This provides a Swagger UI to test and explore all endpoints.

⸻

🚀 AWS Lambda Setup

Step 1: Navigate to Lambda Code
```
cd src/ml_lambda
```
Step 2: Build and push to AWS
```
docker build -t shap-analysis-lambda .
```
# Tag and push to ECR manually

Use AWS CloudFormation or the AWS Console to deploy the image.

⸻

🧪 Unit Testing

See the Unit Test Guide for how to set up and run tests with full coverage.

⸻

🛠️ Key Files & Folders

| File/Folder                   | Description                          |
|-------------------------------|--------------------------------------|
| src/core/settings.py          | Main Django settings                 |
| src/ml_lambda/                | Lambda handler and model loading logic |
| docker-compose.yml            | Defines service stack                |
| .aws/task-definition.json     | AWS ECS task definition              |


⸻

🙌 Contributing
	1.	Fork this repo
	2.	Create a feature branch
	3.	Make your changes
	4.	Open a Pull Request!
